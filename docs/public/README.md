# Public Documentation

This directory contains the public design and future adoption guidance for EnerBy SuperSkills. The project is currently **documentation only**; no reusable workflows or registry packages have been released.

## Document map

- [Architecture](./architecture.md): components, execution flow, adoption model, and boundaries.
- [GitFlow](./gitflow.md): permanent branches, release/hotfix lifecycle, temporary QA, and back-merges.
- [Release strategy](./releases.md): Conventional Commits, Release Please, versioning, compatibility, and optional registries.
- [Ecosystems](./ecosystems.md): intended Rust, JavaScript, Nuxt, .NET, and Python support.
- [Security](./security.md): permissions, pinning, secrets, OIDC, artifacts, and vulnerability reporting.
- [Roadmap](./roadmap.md): implementation stages and release-readiness gates.

## Status vocabulary

All project documents use these labels:

- **Validated:** demonstrated by a linked test, run, artifact, or real repository exercise.
- **Implemented — unvalidated:** code or configuration exists but its operational path has not been exercised.
- **Proposed:** a design decision awaiting implementation or evidence.
- **Deferred:** intentionally excluded from the current milestone.
- **Out of scope:** not part of the product contract.

No capability should move to **Validated** without reproducible evidence.

## Internal documentation

`docs/internal` is a private submodule containing the detailed engineering plan, threat model, ADRs, ecosystem contracts, fixture definitions, implementation runbooks, and release-readiness checklists. Public clones do not need that submodule and must not include its contents.
