# Common Go Tooling & CI Mistakes
## Contents

- [1. No gofmt (or go vet) check in CI](#1-no-gofmt-or-go-vet-check-in-ci)
- [2. Hand-formatting instead of letting gofmt decide](#2-hand-formatting-instead-of-letting-gofmt-decide)
- [3. golangci-lint with enable-all / default: all](#3-golangci-lint-with-enable-all-default-all)
- [4. Treating staticcheck warnings as noise to silence with //nolint everywhere](#4-treating-staticcheck-warnings-as-noise-to-silence-with-nolint-everywhere)
- [5. Ignoring govulncheck](#5-ignoring-govulncheck)
- [6. Not running -race in CI](#6-not-running--race-in-ci)
- [7. Old // +build tags instead of //go:build](#7-old-build-tags-instead-of-gobuild)
- [8. Stale or uncommitted go generate output](#8-stale-or-uncommitted-go-generate-output)
- [9. Relying on go fix to modernize, but past what the go directive allows](#9-relying-on-go-fix-to-modernize-but-past-what-the-go-directive-allows)
- [10. Skipping the explicit linters because "go test already vets"](#10-skipping-the-explicit-linters-because-go-test-already-vets)


Anti-patterns in how LLM-generated Go projects wire (or fail to wire) the detection layer, each with
wrong/right commands or config and a primary-source citation. The policy root
(`go-idiomatic-discipline`) bans the swallowed error and the copied lock; this file holds the depth on
*detecting* that whole class mechanically. The RIGHT examples were exercised on Go 1.26: `gofmt -l`,
`go vet ./...`, `golangci-lint run`, and `govulncheck ./...` were run against a real module.

---

## 1. No `gofmt` (or `go vet`) check in CI

**The problem:** The model formats once locally and never adds a CI gate, so an unformatted or
vet-flagged commit lands and the next diff is full of formatting noise. The check is one line and
catches a whole class. `gofmt` "automatically formats Go source code" ([gofmt blog](https://go.dev/blog/gofmt)); `go vet` "can find errors not caught by the compilers" ([cmd/vet](https://pkg.go.dev/cmd/vet)).

```bash
# WRONG — formatting is "handled" by hoping everyone runs it locally; CI checks neither
go build ./...
go test ./...

# RIGHT — fail the build on any unformatted file, and always vet
test -z "$(gofmt -l .)" || { echo "run gofmt -w ."; gofmt -l .; exit 1; }
go vet ./...
go test -race ./...
```

*Source: [gofmt blog](https://go.dev/blog/gofmt); [cmd/vet](https://pkg.go.dev/cmd/vet). Depth: SKILL §1, §2.*

---

## 2. Hand-formatting instead of letting `gofmt` decide

**The problem:** The model aligns columns, picks brace positions, or argues a style in review. Format
is the tool's job, not a person's: gofmt makes code "easier to maintain" because "mechanical changes to
the source don't cause unrelated changes to the file's formatting; diffs show only the real changes,"
and it is "uncontroversial" ([gofmt blog](https://go.dev/blog/gofmt)).

```bash
# WRONG — manually tweaking spacing / alignment, then debating it in review
# (any hand-applied style will be undone by the next gofmt run anyway)

# RIGHT — format in place; for stricter rules use gofumpt (a gofmt superset)
gofmt -w .
gofumpt -w .   # "gofumpt is happy with a subset of the formats that gofmt is happy with"
```

*Source: [gofmt blog](https://go.dev/blog/gofmt); [gofumpt](https://github.com/mvdan/gofumpt). Depth: SKILL §1.*

---

## 3. `golangci-lint` with `enable-all` / `default: all`

**The problem:** The model sets every linter on "to be thorough." New golangci-lint releases keep adding
linters, so `all` silently enables new and sometimes conflicting checks and **breaks CI on every
upgrade**, while drowning real findings in style noise. Curate up from the documented `standard` default
([golangci-lint](https://golangci-lint.run/)).

```yaml
# WRONG — enables everything; CI breaks the next time golangci-lint adds a linter
version: "2"
linters:
  default: all

# RIGHT — start from the curated default, add linters deliberately
version: "2"
linters:
  default: standard
  enable:
    - errcheck
    - errorlint
    - staticcheck
    - ineffassign
    - bodyclose
```

*Source: [golangci-lint](https://golangci-lint.run/). Depth: SKILL §4; see `ci-pipeline.md`.*

---

## 4. Treating `staticcheck` warnings as noise to silence with `//nolint` everywhere

**The problem:** A staticcheck warning appears and the model sprinkles `//nolint:staticcheck` rather than
fixing the bug. Staticcheck "focuses on checks that produce few to no false positives" ([staticcheck](https://staticcheck.dev/docs/)) — an `SA` finding is almost always a real correctness bug. Blanket suppression turns a working detector off.

```go
// WRONG — suppress the finding instead of fixing the bug it names
//nolint:staticcheck
s = fmt.Sprintf("%s", x) // SA/S: pointless Sprintf — silenced, not fixed

// RIGHT — fix what it found; reserve //nolint for the rare justified exception (with a reason)
s := x
//nolint:errcheck // best-effort cleanup; failure here is non-fatal — documented why
_ = tmp.Close()
```

*Source: [staticcheck](https://staticcheck.dev/docs/); [staticcheck checks](https://staticcheck.dev/docs/checks/). Depth: SKILL §3.*

---

## 5. Ignoring `govulncheck`

**The problem:** The project never scans dependencies, so a known-vulnerable, *called* function ships.
`govulncheck` is low-noise precisely because it "narrow[s] down reports to only those that could affect
the application" ([pkg.go.dev](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck)) — a finding means your code actually calls the vulnerable path.

```bash
# WRONG — dependencies are never scanned; a reachable CVE ships
go test ./...

# RIGHT — scan reachable vulnerabilities in CI
go install golang.org/x/vuln/cmd/govulncheck@latest
govulncheck ./...
# A finding prints the call trace, e.g. "main.main calls language.Parse"; fix via go-modules upgrade.
```

*Source: [govulncheck blog](https://go.dev/blog/govulncheck); [pkg.go.dev](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck). Depth: SKILL §5.*

---

## 6. Not running `-race` in CI

**The problem:** Concurrency tests pass without `-race`, and "it passed once" is mistaken for proof. A
data race is a runtime property no formatter or analyzer can see; only the detector exercising the racy
path reveals it.

```bash
# WRONG — tests run without the detector; races pass silently
go test ./...

# RIGHT — the race detector is part of the test step
go test -race ./...
```

*Source: SKILL §6; depth owned by `go-race-and-memory-model`. Detector: [race detector](https://go.dev/doc/articles/race_detector).*

---

## 7. Old `// +build` tags instead of `//go:build`

**The problem:** The model emits the legacy `// +build` constraint (and often forgets the required blank
line, or mismatches the two lines). The modern, single-line form is `//go:build`, "a condition under which
a file should be included in the package" ([cmd/go](https://pkg.go.dev/cmd/go)); it must precede the
`package` clause and be followed by a blank line. Vet's `buildtag` analyzer flags mismatches.

```go
// WRONG — legacy form (error-prone; superseded)
// +build linux

package platform

// RIGHT — modern form, blank line before package
//go:build linux

package platform
```

*Source: [cmd/go — Build constraints](https://pkg.go.dev/cmd/go). Depth: SKILL §8.*

---

## 8. Stale or uncommitted `go generate` output

**The problem:** The model hand-edits a generated `_string.go`, or changes the source enum and forgets to
re-run `go generate`, so the committed generated code drifts from its source. "Go generate is never run
automatically by go build, go test, and so on. It must be run explicitly" ([cmd/go](https://pkg.go.dev/cmd/go)) — nothing regenerates it for you.

```bash
# WRONG — edit the generated file by hand, or never re-run generate after changing the //go:generate source

# RIGHT — regenerate, commit the output, and gate freshness in CI
go generate ./...
git diff --exit-code   # fails if committed generated code is stale
```

*Source: [cmd/go — Generate](https://pkg.go.dev/cmd/go). Depth: SKILL §7.*

---

## 9. Relying on `go fix` to modernize, but past what the `go` directive allows

**The problem:** The model runs the Go 1.26 `go fix` modernizers (or hand-writes `min`/`max`/range-over-int)
in a module whose `go` directive is older, producing code that won't build for the declared version.
`go fix` is "the home of Go's *modernizers* ... a dependable, push-button way to update Go code bases to
the latest idioms" ([Go 1.26](https://go.dev/doc/go1.26)) — but "latest" means *the version your module
targets*.

```bash
# WRONG — apply modernizers, then ship code using idioms newer than the go directive permits
go fix ./...   # rewrote to min()/range-int while go.mod still says `go 1.20`

# RIGHT — modernize and align the floor; the `go` line gates which idioms are legal
go fix ./...
# bump go.mod's `go` directive to match the idioms the modernizers introduced (see go-version-feature-map)
```

*Source: [Go 1.26](https://go.dev/doc/go1.26). Depth: SKILL §9; floor-gating owned by `go-version-feature-map`.*

---

## 10. Skipping the explicit linters because "`go test` already vets"

**The problem:** The model assumes `go test` covers static analysis. `go test` runs only a *subset* of
vet analyzers and no staticcheck, govulncheck, or formatting check. The deeper checks must be explicit
steps; the explicit `go vet ./...` covers all default analyzers, and "Just run `staticcheck ./...` on your
code in addition to `go vet ./...`" ([staticcheck](https://staticcheck.dev/docs/)).

```bash
# WRONG — "tests pass" treated as "static analysis passed"
go test ./...

# RIGHT — each detector is its own step (or use golangci-lint, which bundles vet + staticcheck)
go vet ./...
staticcheck ./...
golangci-lint run ./...
```

*Source: [staticcheck](https://staticcheck.dev/docs/); [cmd/vet](https://pkg.go.dev/cmd/vet). Depth: SKILL §2–§4.*
