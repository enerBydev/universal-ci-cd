# Architecture

## Purpose

EnerBy SuperSkills is designed as a **CI/CD control plane**, not as a runtime application framework. Consumers should be able to adopt a small initial workflow and progressively enable quality, security, packaging, and publication capabilities without copying an opaque monolith.

The design has four layers:

1. **Policy layer:** Conventional Commit titles, GitFlow source/destination rules, required checks, review rules, and dependency policies.
2. **Reusable workflow layer:** `workflow_call` workflows with explicit inputs, secrets, permissions, outputs, and failure behavior.
3. **Ecosystem adapter layer:** Rust, JavaScript/Nuxt, .NET, and Python setup and verification contracts.
4. **Operational layer:** artifacts, summaries, releases, back-merges, incident recovery, and evidence of validation.

## Execution model

```text
Consumer repository event
        │
        ▼
Branch and title policy
        │
        ▼
Shared preflight and toolchain detection
        │
        ▼
Ecosystem-specific jobs in parallel
        │
        ├── lint / format / typecheck
        ├── unit tests / coverage
        ├── integration / E2E
        ├── build / package smoke
        └── dependency and workflow security
        │
        ▼
Required aggregate gate
        │
        ▼
GitFlow promotion or Release Please proposal
        │
        ├── no registry publication (default)
        └── explicit opt-in publication after separate approval
```

A failed required job must prevent the aggregate gate from succeeding. Optional jobs must be visibly labeled and must never silently become required by changing a reusable workflow minor version.

## Adoption model

The preferred distribution mechanism is a **versioned GitHub repository of reusable workflows and supporting policies**. A caller pins a reviewed tag or SHA and invokes only the workflows it needs.

```yaml
# Illustrative future caller contract; not currently implemented.
jobs:
  ci:
    uses: enerBydev/enerBySuperSkills/.github/workflows/ci-node.yml@<reviewed-ref>
    with:
      ecosystem: nuxt
      node-version: "22"
    permissions:
      contents: read
```

The public contract must document:

- Supported `workflow_call` inputs and defaults.
- Required and optional secrets.
- Minimum caller permissions.
- Produced checks and artifacts.
- Toolchain and operating-system assumptions.
- Compatibility and deprecation policy.
- Whether the job publishes anything; publication must be separate and explicit.

## No mandatory runtime CLI in the initial design

The first version should not require every consumer to install Node.js, Python, or another runtime just to orchestrate CI. GitHub-hosted reusable workflows are the primary interface. Language-specific tooling is installed only in the jobs that need it.

A local scaffolding CLI may be evaluated later for initialization and drift detection, but it must be optional and must not become a hidden runtime dependency for Rust, .NET, or Python consumers.

## Composition over autodetection

Consumers should declare their ecosystem explicitly. Autodetection can assist scaffolding, but it is unsafe as the sole source of truth for monorepos, mixed projects, custom commands, and MAUI/WASM workloads.

When multiple ecosystems are present, the caller composes separate jobs or matrix entries. Shared jobs remain small enough to avoid rebuilding a full toolchain in unrelated jobs.

## Release boundary

Merging routine code into `develop` never publishes a package. Promotion to `main` creates or updates a Release Please proposal. Version tags appear only after that proposal is independently reviewed and merged.

Registry publication is an optional downstream capability with its own dry-run, exact-version validation, provenance requirements, and recovery runbook. OpenCode Registry is an exceptional adapter, not a default output.

## What this system is not

- It is not a replacement for application-specific tests or deployment manifests.
- It is not a promise that one command works across every project in an ecosystem.
- It is not a blanket authorization to publish packages or deploy infrastructure.
- It is not a security boundary for untrusted build scripts or external contributions.
- It is not a guarantee that third-party actions, registries, compilers, or scheduled jobs will never fail.
