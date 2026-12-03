# Security Model

## Default posture

- Repository tokens default to read-only contents.
- Write permissions are granted only to the job that needs them.
- Third-party actions are pinned to full reviewed commit SHAs with version comments and Dependabot maintenance.
- Checkout credentials are not persisted unless a job intentionally pushes a reviewed branch.
- Dependency caches are explicit and justified; publication jobs avoid implicit caches.
- Publication is disabled by default and separated from ordinary CI.
- No secret is written to logs, artifacts, issues, or public documentation.

## Trigger boundaries

`pull_request_target` and unrestricted `workflow_run` are not accepted as convenient shortcuts. A privileged `workflow_run` must be restricted to successful same-repository `main` CI and must not consume untrusted triggering code or artifacts.

Reusable workflows do not make untrusted build scripts safe. Consumers remain responsible for reviewing lockfiles, lifecycle scripts, and external contributions.

## Artifact boundaries

Artifacts must have documented names, paths, retention, and sensitivity. Test results are not the same as coverage, and benchmark artifacts must contain actual benchmark results. Publication artifacts require reproducible build and package verification in the same trusted workflow context.

## Secrets and OIDC

Long-lived registry tokens are exceptional. Trusted Publishing/OIDC is preferred when the registry and repository bootstrap support it. The first registry setup and the first successful publication are separate validation events.

`verify_only` or an ecosystem-equivalent dry-run must stop before installing publication tools, requesting registry credentials, or calling publication endpoints.

## Dependency and workflow analysis

Dependency Review and ecosystem-specific vulnerability scanning are required where supported. Updates are reviewed and never applied with blind force flags. Workflow changes require actionlint, zizmor, shell analysis where applicable, and structural policy tests.

Suppressions must be narrow and include a reason. A clean scan with broad or unexplained suppressions is not accepted as evidence.

## Vulnerability reporting

Use private vulnerability reporting when enabled on the repository:

[Report a vulnerability privately](https://github.com/enerBydev/enerBySuperSkills/security/advisories/new)

Do not open a public issue for an exploitable vulnerability. Include the affected ref, reproduction steps, impact, and a sanitized proof of concept. Never attach real credentials or private documents.
