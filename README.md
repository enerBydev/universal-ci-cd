# Universal CI/CD

**Universal CI/CD engineering system — currently in the documentation and design phase.**

Universal CI/CD is being designed as a versioned collection of reusable GitHub Actions workflows, repository policies, ecosystem adapters, and operational guidance. Its purpose is to provide a secure, reproducible, and progressively adoptable CI/CD baseline across multiple technology stacks.

This is an independent project within the broader **EnerBy SuperSkills** collection; it is not the collection root.

> **Status:** documentation only. No reusable workflow, CLI, template, release, or registry package is currently shipped. Examples in the documentation are design contracts, not executable capabilities yet.

## Design goals

- **Security by default:** least-privilege tokens, reviewed SHA pinning, explicit cache boundaries, protected artifacts, and opt-in publication.
- **Reproducibility:** pinned toolchains, lockfile-aware setup, deterministic verification, and exact-version release checks.
- **GitFlow discipline:** routine integration through `develop`, controlled releases through `main`, temporary QA, hotfixes, and back-merges.
- **Ecosystem specialization:** shared quality gates without pretending that Rust, JavaScript, .NET, and Python require identical commands.
- **Progressive adoption:** consumers can begin with basic CI and add coverage, E2E, security, releases, and registry publication independently.
- **Evidence over claims:** every capability must be marked as validated, implemented-but-unvalidated, proposed, or out of scope.

## Target ecosystems

| Ecosystem | Intended coverage |
|-----------|-------------------|
| Rust | Cargo, Clippy, rustfmt, tests, Dioxus, WASM, browser E2E, crates.io optionally |
| JavaScript/TypeScript | Node.js, npm/pnpm alternatives, ESLint, TypeScript, Vitest, browser tests |
| Nuxt/Vue/Nitro/UnJS | Nuxt build and typecheck, Nitro output, Vue tests, server/browser smoke tests |
| .NET | ASP.NET Core, MAUI, SignalR, xUnit, EF Core, NuGet, Blazor, Aspire, ML.NET, Microsoft.Extensions.AI, Semantic Kernel |
| Python | uv/pip, Ruff, type checking, pytest, coverage, package smoke tests, PyPI optionally |

These are **design targets**, not current claims of adapter support.

## Documentation

- [Public documentation index](docs/public/README.md)
- [System architecture](docs/public/architecture.md)
- [GitFlow and releases](docs/public/gitflow.md)
- [Ecosystem scope](docs/public/ecosystems.md)
- [Security model](docs/public/security.md)
- [Roadmap](docs/public/roadmap.md)

Private engineering documents live in [`enerBydev/universal-ci-cd-docs`](https://github.com/enerBydev/universal-ci-cd-docs), linked at `docs/internal`. They include ADRs, detailed implementation stages, acceptance matrices, threat models, ecosystem runbooks, and release-recovery procedures. Access to that private repository is required to read or update the submodule.

## Repository layout

```text
universal-ci-cd/
├── README.md
└── docs/
    ├── public/       # Public architecture and adoption guidance
    └── internal/     # Private engineering documentation submodule
```

No source code or workflow implementation is included at this stage.

## Planned delivery sequence

1. Complete requirements, architecture, ADRs, threat model, and acceptance matrices.
2. Bootstrap repository governance and the minimal CI kernel.
3. Implement and validate shared workflows and policy checks.
4. Add ecosystem adapters with real fixture repositories.
5. Dogfood the package across representative projects and failure scenarios.
6. Conduct a release-candidate review before creating the first version tag.

Registry publication is optional and ecosystem-specific. npm, crates.io, NuGet, PyPI, and OpenCode publication will never be implied as mandatory for every consumer.

## Contributing and security

The contribution and vulnerability-reporting processes are defined in the public documentation. Do not include credentials or private internal documentation in public issues or pull requests. Do not run publication workflows as a form of testing.
