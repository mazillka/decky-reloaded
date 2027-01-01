---
name: update-packages
description: Update every dependency in a repo to its latest stable version - npm, pnpm, yarn, bun, pip, uv, poetry, cargo, go, dotnet, Gradle and GitHub Actions - checking major bumps for breaking changes and running the project's checks. Use when asked to update, upgrade or bump packages or dependencies, or when a Dependabot pull request fails.
---

# Update packages

Leave the changes uncommitted unless asked.

## 1. Find every manifest

Skip `node_modules`, `.venv`, `vendor` and build output. A repo can have several manifests: check subfolders and `.github/workflows`. Use the package manager the lockfile belongs to, and don't introduce a lockfile. Look at open Dependabot or Renovate pull requests too.

## 2. Check versions

| Ecosystem | Check |
|---|---|
| npm / pnpm / yarn / bun | `<manager> outdated` |
| Python | `uv pip list --outdated`, `poetry show --outdated`, `pip index versions <pkg>` |
| Rust | `cargo update --dry-run`, `cargo search <crate>` |
| Go | `go list -m -u all` |
| .NET | `dotnet list package --outdated` |
| Gradle | the version catalog or build files against each library's releases |
| GitHub Actions | `gh api repos/<owner>/<repo>/releases/latest --jq .tag_name` |

Stable only: no beta, rc or nightly. If nothing is outdated, say so and stop.

## 3. Read the major bumps

Read the release notes for each major in between. Search the repo for removed or renamed APIs, and check minimum runtime versions and config changes. If the fix isn't small, hold that package back and say why.

## 4. Update

- Keep the range style and the dev or production placement.
- Keep packages that must match on the same version (`react` and `react-dom`, a library and its `@types`).
- Actions pinned to a commit SHA stay pinned: use the SHA the release tag points at, following an annotated tag to its commit, and update the version comment.

## 5. Verify

Run the project's types, lint, tests and build. Fix small breakages; revert a package that needs a large fix.

## 6. Report

Package → old → new, with majors marked, what was held back and why, and which checks ran.
