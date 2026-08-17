# The Go Detection Pipeline
## Contents

- [1. The pipeline, in order (fast checks first)](#1-the-pipeline-in-order-fast-checks-first)
- [2. A curated minimal .golangci.yml](#2-a-curated-minimal-golangciyml)
- [3. Mapping: finding -> tool -> authoring skill](#3-mapping-finding---tool---authoring-skill)


A concrete, ordered CI sequence and a curated starting `.golangci.yml`. Every line is tied to *what it
catches* and *which authoring skill it enforces*, so the pipeline is the executable form of the rules the
rest of the Go skill set teaches. Commands below were exercised on Go 1.26.

---

## 1. The pipeline, in order (fast checks first)

Run cheapest, highest-signal checks first so the build fails fast.

```bash
#!/usr/bin/env bash
set -euo pipefail

# 1. Formatting — canonical gofmt; fail if any file is unformatted.   [go-naming-and-style]
#    Use gofumpt -l . instead for the stricter superset.
test -z "$(gofmt -l .)" || { echo "unformatted files:"; gofmt -l .; exit 1; }

# 2. Built-in correctness analyzers (printf, copylocks, lostcancel,
#    loopclosure, stringintconv, waitgroup, ...).                      [§2 of SKILL]
go vet ./...

# 3. Deeper static analysis. EITHER staticcheck directly ...          [go-error-handling, etc.]
staticcheck ./...
#    ... OR golangci-lint, which BUNDLES vet + staticcheck + more, so
#    it can replace steps 2–3:
golangci-lint run ./...

# 4. Reachable known vulnerabilities (only those your code calls).    [go-modules-and-versioning]
govulncheck ./...

# 5. Tests WITH the race detector — the only way to catch data races. [go-race-and-memory-model]
go test -race ./...

# 6. (optional) Prove committed generated code is fresh.              [go-zero-values-and-construction]
go generate ./...
git diff --exit-code
```

**Ordering rationale:** `gofmt` and `go vet` are near-instant and catch the highest-frequency issues, so
they gate first. `staticcheck`/`golangci-lint` are slower but cached. `govulncheck` needs the vuln DB.
`-race` roughly doubles test time, so it runs last. If you adopt `golangci-lint`, drop the standalone
`go vet`/`staticcheck` steps — it runs both (just keep them as separate steps if you want their native
output formats).

**Tool install (pin versions in CI; an older analyzer can fail on newer export data):**

```bash
go install honnef.co/go/tools/cmd/staticcheck@latest
go install golang.org/x/vuln/cmd/govulncheck@latest
# golangci-lint: install via its official script/binary, pinned to a release tag.
```

---

## 2. A curated minimal `.golangci.yml`

Start from the documented `standard` default and **add** linters deliberately. Never set `default: all` —
new releases add linters, so `all` enables unreviewed (often conflicting) checks and breaks CI on upgrade.

```yaml
# .golangci.yml — golangci-lint v2 schema.
# Curate UP from `standard`; each linter below maps to an authoring-skill rule.
version: "2"

linters:
  default: standard          # the curated default set — NOT `all`
  enable:
    - errcheck               # discarded errors / unchecked returns   -> go-error-handling
    - errorlint              # %v-instead-of-%w, == on wrapped errors  -> go-error-handling
    - govet                  # printf, copylocks, lostcancel, ...      -> §2 (vet hub)
    - staticcheck            # SA (bugs) / S (simplify) / ST (style)   -> go-idiomatic-discipline
    - ineffassign            # assignments whose value is never read
    - bodyclose              # unclosed HTTP response bodies           -> go-error-handling (Close)
    - noctx                  # HTTP/DB calls without a context         -> go-context
    - rowserrcheck           # unchecked sql.Rows.Err()                -> go-error-handling
    - copyloopvar            # redundant loop-var copies (1.22+)       -> go-version-feature-map
    - exhaustive             # non-exhaustive enum switches            -> go-zero-values-and-construction

  settings:
    errcheck:
      check-type-assertions: true   # flag `v := x.(T)` whose ok is dropped
    staticcheck:
      checks:
        - all                       # within staticcheck, all SA/S/ST is low-noise by design

formatters:
  enable:
    - gofumpt                # stricter gofmt superset                 -> go-naming-and-style

issues:
  max-same-issues: 0         # report every occurrence, not a sample
```

**Why these and not "everything":**

- Each `enable`d linter corresponds to a rule an authoring skill already teaches — the config is the
  enforcement surface for those skills, not a grab-bag.
- `staticcheck`'s own `checks: [all]` is safe because staticcheck "focuses on checks that produce few to
  no false positives"; that is *not* true of golangci-lint's full linter set, which mixes opinionated and
  conflicting style linters.
- Adding a linter is a deliberate, reviewed decision. Removing the implicit churn of `default: all` is the
  single biggest source of stable lint config across Go upgrades.

---

## 3. Mapping: finding -> tool -> authoring skill

The pipeline exists so that each rule from the authoring skills has a mechanical detector:

| The rule (authoring skill) | Detected by |
|---|---|
| Don't discard errors (`go-error-handling`, root) | `errcheck`; vet `errorsas` |
| `%w` not `%v`; no `==` on wrapped errors (`go-error-handling`) | `errorlint` |
| Never copy a `Mutex` (`go-sync-primitives`) | vet `copylocks` |
| Always `defer cancel()` (`go-context`) | vet `lostcancel` |
| No loop-var capture in goroutines (`go-concurrency-goroutines`) | vet `loopclosure` |
| Correct `sync.WaitGroup` use (`go-concurrency-goroutines`) | vet `waitgroup` (1.25) |
| No `string(int)` rune trap (`go-strings-bytes-runes`) | vet `stringintconv` |
| Keyed composite literals (`go-zero-values-and-construction`) | vet `composites` |
| Exhaustive enum switches (`go-zero-values-and-construction`) | `exhaustive` |
| Canonical formatting (`go-naming-and-style`) | `gofmt -l` / `gofumpt` |
| No data races (`go-race-and-memory-model`) | `go test -race` |
| No reachable CVEs (`go-modules-and-versioning`) | `govulncheck` |
| Modern idioms for the `go` directive (`go-version-feature-map`) | `go fix` modernizers |

A green pipeline is the evidence that the authoring rules actually hold in the tree — not a reviewer's
recollection that they were followed.
