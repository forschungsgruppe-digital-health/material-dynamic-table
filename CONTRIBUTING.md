# Contributing

Thank you for your interest in contributing to **material-dynamic-table**, the Angular library
maintained by **TU Dresden / Forschungsgruppe Digital Health (FGDH)**.

## Setup

```bash
git clone https://github.com/forschungsgruppe-digital-health/material-dynamic-table.git
cd material-dynamic-table
npm ci --legacy-peer-deps
```

Build the library and run the demo app (Node 22; see [README.md](README.md) for the full
hot-reload loop):

```bash
npm start   # ng serve — demo app on http://localhost:4200
```

## Branching

Two long-lived branches: `dev` integrates, `master` releases.

- **`dev`** — integration branch and the target of every feature PR. Each push to `dev` deploys the demo app to GitHub Pages (`pages-preview` workflow): <https://forschungsgruppe-digital-health.github.io/material-dynamic-table/>.
- **`master`** — always releasable; releases are tagged here (see [RELEASE.md](RELEASE.md)).
- **Short-lived branches** off `dev`: `feat/<description>`, `fix/<description>`, `docs/<description>`, `chore/<description>` (also `refactor/`, `test/`, `build/`, `ci/`, `perf/`). Keep them small and rebase/merge often.
- **Flow:**
  1. feature branch → PR into `dev` → **squash-merge** (the Conventional-Commit PR title becomes the commit).
  2. When `dev` is ready to ship: PR `dev` → `master` → **merge commit, not squash**. Squashing would collapse all feature commits into one and release-please would lose the individual changelog entries and the correct version bump.
  3. release-please opens/updates the release PR on `master` → merging it cuts the tag and publishes the package.
- **Protection:** PRs are mandatory; direct pushes to `master` and `dev` are blocked. Merge requires green CI and review.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/): `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`, `build`, `ci`. A breaking change uses `!` (e.g. `feat!:`) or a `BREAKING CHANGE:` footer.

Example: `feat(table): add per-column sticky option`

The commit type drives the version bump (see [VERSIONING.md](VERSIONING.md)). **PR titles must also be Conventional-Commit-formatted** — they become the squash-merge commit and feed the changelog/version automation; the `pr-lint` workflow enforces this.

## Versioning & releases

The library is versioned with [SemVer](https://semver.org/) — see **[VERSIONING.md](VERSIONING.md)**. The published package version lives in `projects/material-dynamic-table/package.json`. Releases are cut from `master` per the runbook in **[RELEASE.md](RELEASE.md)** (engine: release-please, PR-based). The [CHANGELOG.md](CHANGELOG.md) follows Keep a Changelog.

## Pull request rules

- Tests green (CI must pass: `build`, `test`, demo build; linting is not wired yet, see `ci.yml`).
- One logical change per PR; keep diffs reviewable.
- Update the relevant docs (`README.md` for usage/API, `VERSIONING.md`/`RELEASE.md` for process) in the same PR as any change they describe.
- No ADR is required in this repository (it is a self-contained library; ADRs live in the patient-portal repo that consumes it).
- Keep the existing code style; an ESLint setup (`ng add angular-eslint`) is a planned follow-up.

## Security reports

Please report security issues privately to the maintainers rather than opening a public issue.
