# Release Strategy

## Principles

- Versions originate only from `main`.
- Conventional Commit titles drive Release Please proposals.
- A release PR is reviewed independently from code promotion.
- Pre-1.0 breaking changes bump the minor version rather than creating an unreviewed 1.0 milestone.
- Registry publication is optional, ecosystem-specific, and disabled by default.
- Every publication workflow needs a non-publishing verification mode and exact-version checks.

## Versioned public contract

A major version of EnerBy SuperSkills represents the reusable-workflow contract: input names, required secrets, produced checks, output artifacts, and compatibility guarantees. Breaking changes include:

- Removing or renaming a required input.
- Changing an existing optional job into a required job without a migration path.
- Requiring a new secret or broader token permission.
- Removing a supported toolchain version without notice.
- Changing the meaning or destination of an artifact.
- Altering publication behavior or tag conventions.

Consumers should pin a reviewed tag or full SHA. Floating references such as `@main` are for development fixtures only and must never be recommended for production callers.

## Changelog

Release Please groups entries into explicit sections for features, fixes, performance, reverts, documentation, refactoring, tests, build, CI, and maintenance. Style-only commits may remain hidden. Security-relevant dependency updates must remain visible even when categorized as maintenance.

## Optional registry adapters

| Registry | Status in the design | Required evidence before advertising support |
|----------|----------------------|-----------------------------------------------|
| npm | Optional adapter | OTP/bootstrap or Trusted Publishing, exact-version registry readback, clean consumer installation, CLI smoke when applicable |
| crates.io | Optional adapter | Package verification, registry readback, and a real published-crate installation test |
| NuGet | Optional adapter | Package validation, signature/provenance checks, registry readback, and clean package restore |
| PyPI | Optional adapter | Trusted Publishing or reviewed token flow, attestations, exact-version readback, clean wheel/sdist installation |
| OpenCode Registry | Exceptional adapter | Token, a validated publishing command, and a successful registry readback |

No adapter is considered validated from YAML inspection alone. A non-publishing dry-run proves verification behavior, not registry delivery.

## Release recovery

A recovery run must check out the exact requested tag and verify that:

1. The checked-out commit has that exact tag.
2. The tag matches the version metadata.
3. The full verification suite passes.
4. The version published to the registry, when publication is enabled, equals the expected version.

`verify_only` stops before installing publication tools or calling the registry. A failure after publication requires a new corrective version; an already-published immutable version is never overwritten.
