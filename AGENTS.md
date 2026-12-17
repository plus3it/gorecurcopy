# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

`gorecurcopy` is a small Go library. It exports `CopyDirectory(src, dst string) error` in `gorecurcopy.go`, which copies a directory tree recursively with no external dependencies. The module path is `github.com/plus3it/gorecurcopy`. Other Go programs import it. The repository has no `main` package.

### Checks you can run

- `make lint`: the tardigrade-ci lint targets (editorconfig, YAML, and others).
- `make golint`: runs `golint ./...`. It needs `golint` installed; CI installs it with `go install golang.org/x/lint/golint@latest`.
- `make fmt`: formats Go files in place with `gofmt -s -w`.
- `make test`: runs `go test ./... -timeout=30s -parallel=4`.
- `make build`: runs `fmt`, `lint`, `test`, and then `go install`. The `fmt` step rewrites Go files.

### Files

- `gorecurcopy.go`: the whole library.
- `gorecurcopy_test.go`: the tests. They copy `tests/test1` to a hidden directory in the working directory and compare the result.
- `tests/test1/`: fixture files that the tests copy. Don't change them without updating the tests.

### Testing

- Run `make test`, or `go test ./...`. CI runs `go test ./...`.
- Run `make golint` and `make lint` as well.

### CI/CD

- `.github/workflows/lint.yml` (`Run lint and static analysis checks`) runs on pull requests. The `lint` job calls the reusable `plus3it/actions-workflows` `lint.yml`, which runs `make docker/run target="lint"` and actionlint. The `golint` job installs `golint` and runs `make golint`.
- `.github/workflows/test.yml` (`Run test jobs`) runs on pull requests. It runs `go mod download` and `go test ./...` on ubuntu, windows, and macOS, with the Go version from `go.mod`.
- `.github/dependabot.yml` watches `github-actions`, `docker`, and `gomod` weekly.
- `.mergify.yml` approves and merges Dependabot pull requests.
- There is no `release.yml`.

### Releases

This repository has no `.bumpversion.cfg`, no `CHANGELOG.md`, and no release workflow. Don't add a changelog entry or run `make bumpversion/*`. The only tag is `v0.0.1`. A person creates any release.
