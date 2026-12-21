# Development Workflows

Terraform-only repository for portal-core shared services. Branch strategy, triggers, and flows below.

## Branch Strategy & Triggers

### Feature Development (feature/*, bugfix/*, hotfix/*)
- **build-and-test.yml**: Runs on pushes to these branches that change `terraform/**` or the workflow itself
  - Executes `terraform-plan-dev-push` for Development, separate from the required PR check
  - No apply or production actions

### Pull Requests → main
**PR Verify** (`pr-verify.yml`) handles source events. **PR Controls** (`pr-controls.yml`) listens only for label additions and calls the same Terraform jobs for eligible requests. Keeping `labeled` out of PR Verify prevents a skipped label run from making GitHub expect a fresh required check. Both workflows skip work on drafts.

| Event | Work requested |
| --- | --- |
| `opened`, `synchronize`, `reopened`, `ready_for_review` | Dev plan, including Dependabot and Copilot. With `deploy-dev` present, Dev plan/apply replaces the standalone plan (Dependabot runs neither Dev job in this case). With `run-prd-plan` present, also plan Prd. |
| Add `deploy-dev` | Dev plan/apply only, except on Dependabot PRs. |
| Add `run-prd-plan` | Prd plan only, even if `deploy-dev` is already present. |
| Add any other label | PR Controls skips its call. No PR Verify run. |
| Remove a label | No run. The new label set applies on the next source event. |

Each eligible control has its own workflow concurrency group. Source runs serialize per PR without cancelling active work, including Dev applies. Competing PR Terraform jobs use `queue: max` on the existing Dev and Prd locks so a control does not replace a pending source job. Environment approvals still apply. Code Quality and Dependabot policy checks do not run on label changes.

For merge, check the current head's required `terraform-plan-dev`, `devops-secure-scanning / DevOps Secure Scanning` and `dependabot-policy` results. Only non-draft source events run the `terraform-plan-dev` gate. It requires `terraform-plan-dev-preview` to succeed without `deploy-dev`, or `terraform-plan-and-apply-dev` to succeed with it, and the other job to be skipped. The gate runs no Terraform. Branch pushes and label-only runs cannot substitute for it.

If a Dependabot PR carries `deploy-dev` on a source event, neither Dev job runs and the gate fails. Remove the label and trigger fresh source validation (for example, reopen the PR). Re-running the old event retains the old labels.

### Main Branch (on merge)
- **deploy-prd.yml**: Promotion pipeline
  - Dev plan/apply → Prd plan/apply on pushes changing `terraform/**` or `deploy-prd.yml`, or manual dispatch
  - Weekly schedule (Wednesday 02:00 UTC): Prd only
  - Workflow-level concurrency prevents overlapping runs

### On-Demand
- **deploy-dev.yml**: Manual dispatch to refresh Development (plan+apply)

## Standard Developer Flow

```bash
# Common local validation
terraform -chdir=terraform init -lockfile=readonly -backend-config=backends/dev.backend.hcl
terraform -chdir=terraform plan -var-file=tfvars/dev.tfvars
```

### Feature Branch → PR → Merge Flow

```mermaid
graph TD
    A[Create feature branch] --> B[Commit changes]
    B --> C{Matching feature push?}
    C -->|Yes| D["build-and-test (Dev plan)"]
    C -->|No| E[Open non-draft PR to main]
    D --> E
    E --> F[pr-verify triggers]
    F --> G[Dev TF Plan without deploy-dev]
    G --> H{Add run-prd-plan label?}
    H -->|Yes| I[PR Controls requests Prd TF Plan]
    H -->|No| J[Review & Approve]
    I --> J
    J --> K[Merge PR]
    K --> L[deploy-prd on matching paths only]
    L --> M[Dev Apply]
    M --> N[Prd Apply]
    
    style D fill:#e1f5ff
    style F fill:#e1f5ff
    style L fill:#ffe1e1
    style M fill:#90EE90
    style N fill:#FFB6C1
```

### Infrastructure Notes
- Plans and applies use OIDC with environment-scoped variables: `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`
- Concurrency groups: `${{ github.repository }}-dev` and `${{ github.repository }}-prd`

## Quick Reference

| Scenario           | Workflow       | Trigger                | Terraform     | Deploy |
| ------------------ | -------------- | ---------------------- | ------------- | ------ |
| Feature commit     | build-and-test | Matching push          | Dev plan      | ❌      |
| PR validation      | pr-verify      | Non-draft source event, no controls | Dev plan | ❌ |
| PR Dev deployment  | pr-verify (source) or pr-controls (addition) | `deploy-dev` (not Dependabot) | Dev apply | ✅ |
| PR Prd preview     | pr-verify (source) or pr-controls (addition) | `run-prd-plan` | Prd plan | ❌ |
| Merge to main      | deploy-prd     | Matching push          | Dev+Prd apply | ✅      |
| Manual dev refresh | deploy-dev     | Manual dispatch        | Dev apply     | ✅      |

## Environment Variables

Defined in GitHub environments:
- `AZURE_CLIENT_ID`
- `AZURE_TENANT_ID`
- `AZURE_SUBSCRIPTION_ID`
