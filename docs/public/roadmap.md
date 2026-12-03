# Roadmap

## Phase 0 — Documentation and contracts

- Requirements traceability and baseline lessons learned.
- Architecture, ADRs, threat model, and status vocabulary.
- Ecosystem contracts and fixture matrix.
- GitFlow, versioning, security, release, and incident runbooks.
- Acceptance criteria for every later implementation phase.

**Exit condition:** public and private documentation repositories are initialized and linked; no unresolved contradiction exists in the core design.

## Phase 1 — Repository and policy foundation

- Branch creation and protection for `main` and `develop`.
- Conventional Commit and Branch Policy checks with positive/negative tests.
- Dependency Review, issue/PR templates, labels, and CodeRabbit coverage.
- actionlint, zizmor, YAML/schema checks, and SHA-pinned action maintenance.

**Exit condition:** valid and invalid GitFlow PRs behave as documented without administrator bypasses.

## Phase 2 — Minimal reusable CI kernel

- `workflow_call` contracts and least-privilege defaults.
- Aggregate required gate and explicit optional-job semantics.
- Reproducible setup, logs, summaries, and artifacts.
- Safe fixture demonstrating success and meaningful failure.

**Exit condition:** a clean external consumer can pin a reviewed ref and run a minimal CI job without installing an orchestration CLI.

## Phase 3 — Ecosystem adapters

- JavaScript/TypeScript baseline, followed by Nuxt/Nitro.
- Python baseline.
- Rust host targets, followed by Dioxus/WASM.
- .NET baseline, followed by Blazor/SignalR/EF Core and specialized MAUI/Aspire/ML workloads.

The order is a risk-management proposal, not a commitment to support one stack by copying another stack's commands.

**Exit condition:** every advertised adapter passes its real success/failure fixtures and documents limitations.

## Phase 4 — Releases and optional publication

- Release Please and changelog validation on `main`.
- Safe release recovery and back-merge exercise.
- Optional npm, PyPI, crates.io, and NuGet adapters, prioritized by actual project need.
- OpenCode only as an exceptional adapter.

**Exit condition:** at least one intentional release validates versioning and back-merge behavior; publication claims are made only for registries actually verified.

## Phase 5 — Dogfooding and first stable contract

- Representative external consumer repositories.
- Compatibility, failure-injection, cache, and permission tests.
- Performance trends and maintenance runbooks.
- Deprecation and migration policy review.

**Exit condition:** release-candidate review accepts the evidence matrix and known limitations before the first stable contract tag.
