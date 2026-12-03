# Ecosystem Scope

The package will use shared policy and orchestration with ecosystem-specific adapters. A shared job name does not imply an identical command or toolchain across languages.

## Support levels

- **Core:** required CI, build, unit tests, package smoke, and release-readiness fixtures.
- **Extended:** integration, E2E, coverage, benchmarks, and optional packaging.
- **Exceptional:** uncommon registries, specialized platforms, or project-specific services.

## Planned matrix

| Stack | Core verification targets | Extended or optional targets |
|-------|---------------------------|------------------------------|
| Rust | Pinned Cargo toolchain, rustfmt, Clippy, tests, build | Dioxus, WASM targets, browser E2E, coverage, crates.io |
| JavaScript/TypeScript | Lockfile-aware install, ESLint, TypeScript, unit tests, build | Browser E2E, coverage, npm package smoke and publication |
| Nuxt/Vue/Nitro/UnJS | Nuxt/Vue type checks, unit tests, production build | Nitro server smoke, browser journeys, deployment-specific checks |
| .NET | `global.json` SDK, restore, build, format, xUnit, package smoke | MAUI workloads, SignalR, EF Core, Blazor, Aspire, ML.NET, Semantic Kernel, NuGet |
| Python | Locked dependencies, Ruff, type checking, pytest, build and install smoke | Coverage, integration services, PyPI and attestations |

## Design constraints

### Rust and WASM

The host target and WASM target are different contracts. Browser and Dioxus checks require explicit toolchain targets, asset generation, and a real browser/server smoke path. A host-only `cargo test` is not evidence of WASM compatibility.

### Nuxt, Nitro, and browser applications

Type checking and production builds do not prove server startup or browser behavior. Fixtures must include a Nitro server smoke test and at least one browser journey when those capabilities are enabled.

### .NET and MAUI

`global.json` is the SDK contract. MAUI workloads and target frameworks determine the runner OS; they must not be placed on a generic Linux job by default. EF Core migrations require explicit opt-in and non-destructive validation.

### Python

The lockfile and package manager are part of reproducibility. `uv` is the preferred default to evaluate, with documented pip alternatives. Build success alone is insufficient; wheel/sdist installation and import smoke tests are required for package projects.

## Adapter acceptance rule

An adapter is ready only when:

1. Its commands and toolchain are pinned and documented.
2. Its success and failure fixtures produce the expected result.
3. Required jobs fail on meaningful regressions.
4. Optional jobs are clearly identified and do not block unrelated consumers.
5. Package and publication behavior, if present, has clean-consumer and exact-version evidence.
6. Public documentation states limitations and supported platforms.
