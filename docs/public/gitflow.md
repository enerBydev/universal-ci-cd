# GitFlow

EnerBy SuperSkills adopts the GitFlow model validated during the preceding repository hardening work. The model is designed for reviewed releases, not continuous deployment from every integration commit.

## Branch responsibilities

| Branch | Purpose | Allowed lifecycle |
|--------|---------|-------------------|
| `main` | Production/release source, version metadata, changelog, and tags | Permanent and protected |
| `develop` | Routine integration | Permanent and protected |
| `feature/*`, `fix/*`, `ci/*`, `docs/*`, `test/*`, etc. | Short-lived routine work | PR to `develop` |
| `release/X.Y.Z` | Stabilization of a release candidate | From `develop`, PR to `main` |
| `staging/X.Y.Z` | Optional temporary QA for the matching release | From `release/X.Y.Z`; delete after QA |
| `hotfix/*` | Urgent correction of production code | From `main`, PR to `main` |
| `sync/main-to-develop-*` | Post-release back-merge | PR to `develop` |

`feature/* → main`, `develop → main`, `release/* → develop`, and `staging/* → main` are rejected by an executable branch-policy check.

## Merge strategy

- **Squash:** routine feature, fix, documentation, CI, and Release Please PRs.
- **Merge commit:** `release/* → main`, `hotfix/* → main`, and post-release back-merges.
- **Rebase merge:** disabled on protected branches.

Protected branches require current checks, resolved review conversations, and administrator enforcement. Force pushes and deletion of permanent branches are disabled. A solo-maintainer repository may require zero additional formal approvals while still requiring PRs, review evidence, and resolved conversations.

## Routine flow

1. Create a short-lived branch from `develop`.
2. Open a PR to `develop` with a Conventional Commit title.
3. Pass policy, CI, Dependency Review, security checks, and review.
4. Squash merge and delete the work branch.

## Release flow

1. Create `release/X.Y.Z` from `develop`.
2. Accept only stabilization PRs into the release branch.
3. Optionally create `staging/X.Y.Z` for temporary QA; staging never publishes.
4. Promote the release to `main` with a merge commit after all required checks.
5. Successful CI on `main` allows Release Please to create or update its version/changelog PR.
6. Review that PR independently. Merging it creates the `v*` tag and GitHub Release.
7. Run optional registry publication only when that ecosystem and release were explicitly enabled.
8. After a stable GitHub Release, open a `main → develop` back-merge PR and merge it with a merge commit.

The Release Please PR is never merged merely to finish a code promotion. Versioning and publication are separate decisions.

## Hotfix flow

1. Create `hotfix/<description>` from `main`.
2. Open a PR to `main` without bypassing required checks.
3. Merge with a merge commit and review the Release Please patch proposal separately.
4. Publish only through the intended release path.
5. Complete the post-release back-merge so the correction is retained in subsequent development.

## Operational safeguards

- Closing and reopening a PR is preferable to bypassing protection when GitHub fails to attach checks.
- Manual workflow runs provide evidence but do not replace checks associated with a PR.
- Merge conflicts in a back-merge fail visibly and require a new manual sync branch; no force-push is permitted.
- Branch policies and their positive/negative cases are executable tests, not only documentation.
