# Common Go Module and Versioning Mistakes
## Contents

- [1. Importing a v2+ module without /v2](#1-importing-a-v2-module-without-v2)
- [2. Not committing go.sum (or .gitignore-ing it)](#2-not-committing-gosum-or-gitignore-ing-it)
- [3. Hand-editing go.mod/go.sum instead of using the tool](#3-hand-editing-gomodgosum-instead-of-using-the-tool)
- [4. Shipping a replace directive to consumers](#4-shipping-a-replace-directive-to-consumers)
- [5. Assuming go get fetches the latest of everything (MVS)](#5-assuming-go-get-fetches-the-latest-of-everything-mvs)
- [6. Forgetting go mod tidy before committing](#6-forgetting-go-mod-tidy-before-committing)
- [7. The tools.go blank-import hack instead of tool directives (1.24)](#7-the-toolsgo-blank-import-hack-instead-of-tool-directives-124)
- [8. Committing go.work](#8-committing-gowork)
- [9. Bumping the go directive without realizing it gates features and the floor](#9-bumping-the-go-directive-without-realizing-it-gates-features-and-the-floor)
- [10. Using go get to install a command-line tool](#10-using-go-get-to-install-a-command-line-tool)


Anti-patterns in LLM-generated Go module management, each with wrong/right code or commands and a
primary-source citation. The policy root (`go-idiomatic-discipline`) bans fighting the toolchain;
this file holds the depth for the `go.mod`/`go.sum` lifecycle, semantic import versioning, MVS, and
the directive set. Commands shown were verified against Go 1.26.0.

---

## 1. Importing a v2+ module without `/v2`

**The problem:** The model writes `import "github.com/example/mod"` for a module that is now at v2,
and the build fails with "no required module provides package" — or silently stays on v1 forever.
Starting at v2, "module paths must have a major version suffix like `/v2` that matches the major
version" ([Modules Reference](https://go.dev/ref/mod)), and the suffix is part of the *import* path,
not just the module path. This is the single most common module error.

```go
// WRONG — v2+ import without the suffix; resolves to v1.x only
import "github.com/example/mod"

// RIGHT — the major version is in the import path
import "github.com/example/mod/v2"
```

*Source: [Modules Reference — Major version suffixes](https://go.dev/ref/mod); [Module Version Numbering](https://go.dev/doc/modules/version-numbers). Depth: this skill, §3.*

---

## 2. Not committing `go.sum` (or `.gitignore`-ing it)

**The problem:** The model treats `go.sum` as a generated lockfile that doesn't belong in the repo
and excludes it. `go.sum` is the supply-chain integrity record: the `go` command uses it "to ensure
the modules your project depends on do not change unexpectedly, whether for malicious, accidental, or
other reasons. Both `go.mod` and `go.sum` should be checked into version control" ([Using Go
Modules](https://go.dev/blog/using-go-modules)). Without it, a teammate or CI cannot verify they
fetched the same bytes.

```bash
# WRONG — go.sum is integrity, not a disposable artifact
echo "go.sum" >> .gitignore

# RIGHT — commit both files; go mod verify checks the cache against go.sum
git add go.mod go.sum
go mod verify   # -> "all modules verified"
```

*Source: [Using Go Modules](https://go.dev/blog/using-go-modules). Depth: this skill, §1.*

---

## 3. Hand-editing `go.mod`/`go.sum` instead of using the tool

**The problem:** The model appends a `require` line (or edits a version) by writing to `go.mod`
directly. The matching checksum is never added to `go.sum`, so the next build fails — or the require
list drifts out of sync with the imports. The `go` command owns these files: `go get` "adds `require`
directives to your go.mod file" and records the checksum ([Managing
Dependencies](https://go.dev/doc/modules/managing-dependencies)).

```bash
# WRONG — go.sum now lacks the checksum for v1.5.2
echo 'require rsc.io/quote v1.5.2' >> go.mod

# RIGHT — go get edits go.mod and writes go.sum together
go get rsc.io/quote@v1.5.2
# (for scripted, validated edits to the go/toolchain/replace lines, use `go mod edit`)
```

*Source: [Managing Dependencies](https://go.dev/doc/modules/managing-dependencies); [Modules Reference](https://go.dev/ref/mod). Depth: this skill, §1.*

---

## 4. Shipping a `replace` directive to consumers

**The problem:** The model leaves a local `replace` (pointing at a fork or a `../` path) in a module
it publishes, expecting downstream users to pick it up. They never will: "`replace` directives only
apply in the main module's `go.mod` file and are ignored in other modules" ([Modules
Reference](https://go.dev/ref/mod)). A shipped `replace` is dead weight that signals an unfinished
local hack — and a relative path breaks anyone who fetches the module.

```
// WRONG — in a published library's go.mod; a no-op for every consumer
replace github.com/example/dep => ../dep

// RIGHT — depend on a real published version; use a workspace (go.work) for local dev
require github.com/example/dep v1.2.0
```

*Source: [Modules Reference — replace directive](https://go.dev/ref/mod). Depth: this skill, §6, §8.*

---

## 5. Assuming `go get` fetches the latest of everything (MVS)

**The problem:** The model believes adding or building a module pulls the newest version of every
dependency, then is surprised a transitive dep "didn't upgrade." Go uses Minimal Version Selection:
the build list is "the minimum versions that satisfy all requirements" ([Modules
Reference](https://go.dev/ref/mod)). Upgrades are explicit; nothing floats forward on its own.

```bash
# WRONG MENTAL MODEL — "this grabs the newest of all deps"
go build ./...

# RIGHT — to actually move forward, ask for it explicitly
go get example.com/dep@latest      # newest tagged version of one dep
go get -u ./...                    # upgrade direct + indirect deps of these packages
```

*Source: [Modules Reference — Minimal version selection](https://go.dev/ref/mod); [Managing Dependencies](https://go.dev/doc/modules/managing-dependencies). Depth: this skill, §2.*

---

## 6. Forgetting `go mod tidy` before committing

**The problem:** The model adds or removes imports but never reconciles `go.mod`, leaving unused
requires or missing ones. `go mod tidy` "edits your go.mod file to add modules that are necessary but
missing. It also removes unused modules that don't provide any relevant packages" ([Managing
Dependencies](https://go.dev/doc/modules/managing-dependencies)). A non-tidy `go.mod` is a routine
review bounce and a CI failure (`go mod tidy` diff checks are common).

```bash
# WRONG — commit with a stale require list after changing imports
git commit -am "add feature"

# RIGHT — reconcile first; commit the result
go mod tidy
git add go.mod go.sum && git commit -m "add feature"
```

*Source: [Managing Dependencies](https://go.dev/doc/modules/managing-dependencies). Depth: this skill, §5.*

---

## 7. The `tools.go` blank-import hack instead of `tool` directives (1.24)

**The problem:** On a Go 1.24+ module, the model still pins build tools with a fake `tools.go` file
full of blank imports and a build tag. Since Go 1.24 a "`tool` directive adds a package as a
dependency of the current module ... [and] makes it available to run with `go tool`" ([Modules
Reference](https://go.dev/ref/mod)) — the workaround is obsolete.

```go
// WRONG (pre-1.24 hack) — tools.go: a non-building file just to retain the dependency
//go:build tools
package tools
import _ "golang.org/x/tools/cmd/stringer"
```

```bash
# RIGHT (1.24+) — a real directive, runnable via `go tool`
go get -tool golang.org/x/tools/cmd/stringer   # adds `tool ...` to go.mod
go tool stringer -type=Pill
```

*Source: [Modules Reference — tool directive](https://go.dev/ref/mod). Depth: this skill, §7.*

---

## 8. Committing `go.work`

**The problem:** The model creates a workspace for local multi-module dev and checks `go.work` into
the repo. Go advises against it: "It is generally inadvisable to commit go.work files into version
control systems" — a checked-in file "might override a developer's own `go.work`" and "may cause a
continuous integration (CI) system to ... test the wrong versions of a module's dependencies"
([Modules Reference](https://go.dev/ref/mod)). It is local configuration.

```bash
# WRONG — go.work is local dev state, not project state
git add go.work go.work.sum

# RIGHT — ignore it; let CI test the module as published
echo "go.work" >> .gitignore
echo "go.work.sum" >> .gitignore
```

*Source: [Modules Reference — Workspaces](https://go.dev/ref/mod). Depth: this skill, §8.*

---

## 9. Bumping the `go` directive without realizing it gates features and the floor

**The problem:** The model raises the `go` line to silence a "requires go >= 1.X" message or to use a
new feature, not realizing the line "sets the minimum version of Go required to use this module" and
that "the compiler rejects use of language features introduced after the version specified by the
`go` directive" ([Modules Reference](https://go.dev/ref/mod)). Raising it both unlocks features *and*
locks out every consumer on an older Go.

```
// WRONG — bumped blindly; now every downstream user must be on >= 1.25 too
go 1.25.0

// RIGHT — set it deliberately to the lowest version your code actually needs,
//         and use `toolchain` to *prefer* (not require) a newer build:
go 1.22.0          // you rely on per-iteration loop vars (a 1.22 feature)
toolchain go1.26.0 // build with 1.26 locally/CI, but don't force it on callers
```

Check `go-version-feature-map` for which feature each `go` line unlocks before changing it.

*Source: [Modules Reference — go directive](https://go.dev/ref/mod); [Go Toolchains](https://go.dev/doc/toolchain). Depth: this skill, §4.*

---

## 10. Using `go get` to install a command-line tool

**The problem:** The model runs `go get golang.org/x/tools/cmd/stringer` to install a binary, the way
it worked years ago. Since Go 1.16 `go get` "is more focused on managing requirements in `go.mod`"
and no longer installs commands; `go install pkg@version` is the install path ([Modules
Reference](https://go.dev/ref/mod)). Inside a module that depends on the tool, prefer a `tool`
directive (§7) so the version is pinned in `go.mod`.

```bash
# WRONG — modifies go.mod (or errors); does not cleanly install a global binary
go get golang.org/x/tools/cmd/stringer

# RIGHT — install a versioned binary into GOBIN, independent of the current module
go install golang.org/x/tools/cmd/stringer@latest

# RIGHT (1.24+, when the tool belongs to THIS project) — pin it as a tool dependency
go get -tool golang.org/x/tools/cmd/stringer && go tool stringer -help
```

*Source: [Modules Reference — go install / go get](https://go.dev/ref/mod). Depth: this skill, §5, §7.*
