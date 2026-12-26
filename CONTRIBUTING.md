# Contributing to deck

deck is a terminal slide presenter built with [Bubbletea v2](https://charm.land/bubbletea). It presents markdown files as navigable slide decks with live hot reload, progressive reveal, column layouts, code execution, and vim-style navigation.

## Prerequisites

- [Go](https://go.dev/) (version from `go.mod`)
- [golangci-lint](https://golangci-lint.run/)
- [pre-commit](https://pre-commit.com/) (`pip install pre-commit` or `brew install pre-commit`)

The repository ships a devcontainer (`.devcontainer/`) with the full toolchain preinstalled — opening the repo in it is the quickest way to get a working environment.

## Build, test & lint

```bash
# Build
make build

# Run with the bundled example
make run

# Install globally
make install

# Test
go test ./... -count=1

# Lint
golangci-lint run ./...

# Format
gofmt -l -w .
```

## Terminal verification

From the repo root, run `make run` in a terminal at about 100×30. This opens
[`examples/demo.md`](examples/demo.md); don't use `Ctrl+E` for this check.

1. Press `l` to enter **Features**. The heading starts alone. Press `l` three
   more times: expect one new bullet per press, with earlier bullets retained.
   Press `h` to hide the latest reveal; press `l` to restore it.
2. Press `l` twice more, passing **Code Execution**, to reach **Columns**.
   Expect **Left** (Items A/B) and **Right** (Items C/D) side by side. Resize
   to about 60×24, then back to 100×30 without leaving the slide. Check that
   both columns reflow without overlap, missing items, or clipped edges.
3. Pair the terminal check with the [navigation tests](internal/nav/nav_test.go),
   [window resize and file-change tests](internal/app/app_test.go), and
   [column renderer tests](internal/render/columns_test.go):

   ```bash
   go test ./internal/nav ./internal/app ./internal/render -run 'TestNavigate|TestModel(Navigation|UpdateWindowSize|FileChanged)|TestRenderColumns'
   ```

For a hot-reload spot check, open a temporary copy of the demo with
`go run . "$copy"` and edit the current slide in place from a second shell.
Expect the current slide to redraw without restarting deck.

For a visible change, capture and inspect the affected terminal states and
sizes with fixture data. Embed the captures with state and dimension labels
in the GitHub PR description before review. If you can't attach them, describe
the limitation, repro steps, and what you verified.

## Documentation

Keep documentation current as part of the change, not as a follow-up — update the README and any affected docs in the same PR. A new flag, command, or frontmatter field should be reflected in the README and, where it changes the walkthrough, the embedded `tutorial.md`.

## Before you open a PR

- Make sure all CI checks pass locally first — run the formatter, linter, and tests.
- Run `pre-commit run --all-files` (this repo uses pre-commit hooks).
- The Go pre-commit hooks run gofmt, `go vet`, and `go mod tidy`;
  golangci-lint runs separately (see the [CI workflow](.github/workflows/ci.yml)).

## Branching & commits

- Branch off `main`; never commit directly to `main`.
- Use [Conventional Commits](https://www.conventionalcommits.org/) prefixes (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`, …).
- Sign your commits where possible (`git commit -S`).
- Keep each PR focused; delete dead code rather than commenting it out.

## Pull requests

- Open the PR against `main`.
- Every PR runs CI and an automated code review. Resolve **all** review threads before the PR is merged.
- A PR can be merged once CI is green and all review threads are resolved.

## Releases

Releases are opt-in. Before merging, add one of `semver:patch`, `semver:minor`, or `semver:major` to the PR to cut a release on merge; with no label, merging does not release. A release publishes a single immutable `vX.Y.Z` tag with AI-generated release notes.
