# Agent Safety Margin Checklist

## Capability

- [ ] The launch names the new capability being unlocked.
- [ ] The capability is tied to real evaluations, tests, or observed workflows.
- [ ] Known failure modes are listed.

## Classifier

- [ ] Prohibited use categories are defined.
- [ ] High-risk dual-use categories are defined.
- [ ] Low-risk dual-use categories are defined.
- [ ] Expected false positives are documented.
- [ ] Users have a safe path when a benign task is blocked.

## Entitlement

- [ ] Eligible user roles are named.
- [ ] Model tiers and effort levels are named.
- [ ] Region, customer, or approval constraints are named.
- [ ] Revocation criteria are named.

## Runtime

- [ ] Workspace scope is explicit.
- [ ] Tool and MCP server scope is explicit.
- [ ] Browser, shell, and cloud-environment access is explicit.
- [ ] Human approval checkpoints are explicit.
- [ ] Secrets and production credentials are excluded or separately governed.

## Evidence

- [ ] Logs and artifacts are retained.
- [ ] Human approvals are recorded.
- [ ] Reviewer checks are recorded.
- [ ] Cost and runtime are inspectable.
- [ ] Rollback evidence exists.

## Communication

- [ ] Users can understand why a request was blocked.
- [ ] Admins can inspect policy and entitlement choices.
- [ ] Support can explain model-access changes.
- [ ] Release notes distinguish capability from access policy.
