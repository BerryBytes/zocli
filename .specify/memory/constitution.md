<!--
Sync Impact Report
- Version change: template → 1.0.0
- Added principles: I. CLI-First Command Design, II. Tested Changes,
  III. Quality Gates, IV. Secure & Current Dependencies,
  V. Conventional, Traceable Changes
- Added sections: Technology Constraints, Development Workflow, Governance
- Templates requiring updates: none (plan/spec/tasks templates reference the
  constitution generically)
- Follow-up TODOs: none
- Wording rule: MUST = enforced by repo config/CI; SHOULD = project convention
  not enforced by tooling.
-->

# zocli Constitution

## Core Principles

### I. CLI-First Command Design

zocli is a Go command-line client. User-facing capabilities are exposed as
`cobra` commands under `pkg/cmd/<area>/...`, wired from `cmd/` and `main.go`.
Commands SHOULD write output through the shared `pkg/utils/iostreams` and
`pkg/utils/printer` utilities, as existing commands do. Commands that list
resources SHOULD support the same output formats as their sibling commands.

### II. Tested Changes

`go test ./...` MUST pass: it runs in CI (`make test-cover`), in the release
workflow, and in the `go-unit-tests` pre-commit hook. New or changed command
logic SHOULD come with unit tests. External effects (HTTP requests, terminal
printing) SHOULD sit behind interfaces so they can be mocked with
`golang/mock` / `mockgen` (see the `mock-gen` Makefile target and
`pkg/utils/requester/mock`).

### III. Quality Gates

Code MUST pass `golangci-lint` at the version pinned in
`.github/workflows/golangci-lint.yml`. The pre-commit `golangci-lint` hook uses
whichever version each developer has installed, so it SHOULD match the CI
version. `.pre-commit-config.yaml` defines the local gates (go-fmt,
go-imports, golangci-lint, go-unit-tests, codespell, gitleaks, YAML and
whitespace checks). Contributors SHOULD install them (`pre-commit install`) and
SHOULD NOT skip them.

### IV. Secure & Current Dependencies

The Go version is declared once in `go.mod` (`go` + `toolchain` directives), and
every CI `setup-go` step reads it with `go-version-file: go.mod`. The project
SHOULD stay on a Go release that is still supported upstream. Before a release,
contributors SHOULD run `govulncheck ./...`, and dependency upgrades SHOULD be
limited to what is needed, followed by `go mod tidy`. Secrets MUST NOT be
committed (the gitleaks pre-commit hook checks for this). Sample data lives in
`data.sample/`.

### V. Conventional, Traceable Changes

Commit messages SHOULD follow Conventional Commits as configured in
`commitlint.config.js` (configured, but not yet run by CI or a commit-msg hook): allowed types are feat, fix, docs, style, refactor,
perf, test, build, ci, chore and revert; type and scope are lowercase; the
header is at most 72 characters with no trailing period. The release workflow
(`.github/workflows/releaser.yaml`) picks the version bump from the last commit
message:
- `BREAKING CHANGE` anywhere in it gives a major bump.
- A message starting exactly with `feat:` gives a minor bump. A scoped
  `feat(scope):` does not match, so it gives a patch bump.
- Anything else gives a patch bump.

A release only runs on `workflow_dispatch` or when the commit message contains
`[release]`.

## Technology Constraints

- Language: Go (version pinned in `go.mod`). Builds are `CGO_ENABLED=0` static
  binaries for linux/darwin/windows (amd64/arm64) via the Makefile and
  GoReleaser v2 (`.goreleaser.yaml`).
- CLI stack: `spf13/cobra` + `spf13/pflag`, `AlecAivazis/survey` for prompts,
  `sirupsen/logrus` for logging, `gopkg.in/yaml.v3` for config/manifests.
- New third-party dependencies SHOULD be justified in the feature plan.

## Development Workflow

- The lint and test workflow runs on pushes to `feature/**`, `feat/**`,
  `fix/**`, `fixes/**`, `hotfix/**`, `refactor/**`, `test/**`, `develop` and
  `main`. Branches with other prefixes (e.g. `chore/**`) get no CI.
- Pull requests follow `PULL_REQUEST_TEMPLATE.txt` and the guides in
  `docs/content/contributing/`.
- Feature work uses the spec-kit flow: `/speckit-specify` → (`/speckit-clarify`)
  → `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`. Plans SHOULD
  include a Constitution Check against the principles above.

## Governance

This constitution records zocli's development practice. To amend it, open a
pull request that updates this file and bumps its version (semantic
versioning: MAJOR when a principle is removed or redefined, MINOR when a
principle or section is added, PATCH for clarifications). The same pull request
updates any spec-kit templates the change affects. A MUST rule may only be
added when repo config or CI enforces it.

**Version**: 1.0.0 | **Ratified**: 2026-12-04 | **Last Amended**: 2026-12-04
