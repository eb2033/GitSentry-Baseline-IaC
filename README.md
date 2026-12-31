# GitSentry Baseline IaC

**Intentionally weak baseline for comparison.** Do not use it as a model. It receives
commits from `GitSentry-Baseline-Application`; nothing is deployed from it, and its
Terraform is never applied.

## State

Only `k8s/apps/overlays/baseline/kustomization.yaml` exists, where the baseline
application pipeline writes the image tag.

Planned (WP5): the rest of the baseline manifests, with a base64 Kubernetes Secret
holding a fake value; Terraform; and a one-job workflow that runs `terraform plan` with
a static AWS key, then Gitleaks as the last step.

## Differences from the hardened IaC repo (design)

| Area | Hardened | Baseline |
|------|----------|----------|
| AWS access | OIDC role, 1 hour, behind an approval gate | static IAM user key in repository secrets |
| Terraform | plan and apply | plan only |
| Secret scanning | required check before merge | Gitleaks as the last step |
| Changes to `main` | pull requests only | direct pushes |
| Kubernetes secrets | External Secrets references only | base64 Secret in Git |
| Image reference | `@sha256` digest | tag |
| Push protection | on | off |
