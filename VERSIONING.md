# Versioning

**material-dynamic-table** follows [Semantic Versioning 2.0.0](https://semver.org/). The
published package version is the single source of truth and lives in
**`projects/material-dynamic-table/package.json`** (`version`); the root workspace
`package.json` is not the released artifact. The [CHANGELOG.md](CHANGELOG.md) follows
[Keep a Changelog](https://keepachangelog.com/).

## Scheme

- **MAJOR** — **equals the supported Angular / Angular Material major**: `21.x.y` requires
  Angular `^21`, `22.x.y` will require Angular `^22`. A major bump happens when, and only
  when, the library moves to a new Angular major.
- **MINOR** — new functionality, backward-compatible.
- **PATCH** — backward-compatible fixes.
- **Pre-release** — `-rc.N` for release candidates (e.g. `21.1.0-rc.1`).

### The Angular-major rule

Consumers can read the supported Angular version straight off the package version, so the
major number is reserved for Angular upgrades:

- **Breaking API changes ship together with the next Angular-major upgrade.** Within one
  Angular major, deprecate instead (keep the old input/export working, mark it `@deprecated`,
  remove it in the next Angular-major release).
- **The Angular-upgrade PR** is titled `feat!: support Angular <N>` and carries a
  `BREAKING CHANGE: requires Angular <N>` footer. release-please then bumps `N-1.x.y` → `N.0.0`.
  If the version would otherwise be wrong (e.g. skipping an Angular major), add a
  `Release-As: <N>.0.0` footer to force it.
- **Do not use `!` / `BREAKING CHANGE` in any other PR**: release-please would bump the major
  without an Angular upgrade.
- **CI enforces it:** the `ci` workflow fails when the major of
  `projects/material-dynamic-table/package.json` differs from the major of its
  `@angular/core` peer dependency, so a wrongly bumped release PR cannot go green.

## How versions are computed — Conventional Commits

Versions are derived from [Conventional Commits](https://www.conventionalcommits.org/) (the
project's commit convention, see [CONTRIBUTING.md](CONTRIBUTING.md)):

| Commit type | Bump |
|---|---|
| `fix:` | PATCH |
| `feat:` | MINOR |
| `feat!:` / `BREAKING CHANGE:` footer | MAJOR (Angular-upgrade PRs only, see above) |
| `docs:`/`chore:`/`refactor:`/`test:`/`build:`/`ci:`/`perf:` | none |

release-please only counts commits that touch files under `projects/material-dynamic-table/`
(the released package). Demo-app, workflow and docs-only commits never cause a release.

The automation is **[release-please](https://github.com/googleapis/release-please)** (PR-based,
wired in `.github/workflows/release-please.yml` with `release-please-config.json` +
`.release-please-manifest.json`, `release-type: node` targeting `projects/material-dynamic-table`):
it maintains a "release PR" that accumulates the next version + CHANGELOG entry from merged
commits; merging that PR bumps `projects/material-dynamic-table/package.json`, cuts the `vX.Y.Z`
tag and the GitHub Release, and publishes the package to GitHub Packages. See
[RELEASE.md](RELEASE.md) (incl. the one-time bootstrap tag). The manual procedure remains a
fallback and yields the same result.

## Artifact versions

- **Git tag:** `vX.Y.Z` on `master`.
- **npm package:** `@forschungsgruppe-digital-health/material-dynamic-table@X.Y.Z`, published to
  GitHub Packages (`https://npm.pkg.github.com`). The package version always matches the git tag.

Container image tags are **N/A** — this repository publishes an npm package, not a deployable
image. The demo app on GitHub Pages is a rolling preview of `dev`, not a versioned release.
