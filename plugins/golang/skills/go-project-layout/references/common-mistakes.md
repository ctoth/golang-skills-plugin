# Common Project-Layout Mistakes
## Contents

- [1. A deep pkg/internal/api tree for a tiny program](#1-a-deep-pkginternalapi-tree-for-a-tiny-program)
- [2. The util / common / helpers grab-bag](#2-the-util-common-helpers-grab-bag)
- [3. MVC layer split (models/, controllers/, services/)](#3-mvc-layer-split-models-controllers-services)
- [4. Fat main with all the logic (untestable)](#4-fat-main-with-all-the-logic-untestable)
- [5. Treating golang-standards/project-layout as official](#5-treating-golang-standardsproject-layout-as-official)
- [6. A package named for what it contains, not what it does](#6-a-package-named-for-what-it-contains-not-what-it-does)
- [7. Not using internal/ to hide an API you don't want to support](#7-not-using-internal-to-hide-an-api-you-dont-want-to-support)
- [8. An import cycle from a wrong package boundary](#8-an-import-cycle-from-a-wrong-package-boundary)
- [9. Stutter — repeating the package name in the type, or a redundant wrapper package](#9-stutter-repeating-the-package-name-in-the-type-or-a-redundant-wrapper-package)
- [10. Reaching for pkg/ by reflex](#10-reaching-for-pkg-by-reflex)


Anti-patterns in LLM-generated Go project structure, each with a wrong/right directory tree or package decision and a primary-source citation. The policy root is `go-idiomatic-discipline` (over-structuring is its axis 2); package *names* are owned by `go-naming-and-style`; the module that contains the layout is owned by `go-modules-and-versioning`. The one official source of layout guidance is [go.dev/doc/modules/layout](https://go.dev/doc/modules/layout).

---

## 1. A deep `pkg/internal/api` tree for a tiny program

**The problem:** Asked to start a small tool, the model scaffolds a multi-level directory tree before there is anything to put in it — porting a Java/Node project skeleton. The official guidance starts flat: "A basic Go package has all its code in the project's root directory. The project consists of a single module, which consists of a single package" ([Layout](https://go.dev/doc/modules/layout)). Structure is added only when "Larger packages or commands may benefit from splitting off some functionality into supporting packages" ([Layout](https://go.dev/doc/modules/layout)).

```
WRONG — six directories around a 200-line program
myapp/
  cmd/myapp/main.go
  pkg/
    api/
    models/
    services/
    util/
  internal/
    config/

RIGHT — one flat package; grow into structure when a real boundary appears
myapp/
  go.mod
  myapp.go
  myapp_test.go
```

*Source: [Organizing a Go module](https://go.dev/doc/modules/layout). Depth: `go-idiomatic-discipline` (axis 2 — over-structuring).*

---

## 2. The `util` / `common` / `helpers` grab-bag

**The problem:** The model drops unrelated functions into a package named for what it holds rather than what it does. The name guides no one and the package grows without bound. "Packages named `util`, `common`, or `misc` provide clients with no sense of what the package contains. This makes it harder for clients to use the package and makes it harder for maintainers to keep the package focused" ([Package Names](https://go.dev/blog/package-names)).

```
WRONG — one bag of unrelated helpers
internal/util/
  util.go   // ParseDuration, Slugify, RetryHTTP, ResizeImage, ...

RIGHT — split by responsibility; each package name is a meaningful prefix
internal/timeparse/   // timeparse.Duration
internal/slug/        // slug.Make
internal/httpretry/   // httpretry.Do
```

The cure is structural (split), not cosmetic (renaming `util` to `helpers` keeps the problem). The *name* rule is `go-naming-and-style`; the *decomposition* is this skill.

*Source: [Go Blog — Package Names](https://go.dev/blog/package-names); [Google Best Practices — package naming](https://google.github.io/styleguide/go/best-practices#package-naming). Depth: `go-project-layout`.*

---

## 3. MVC layer split (`models/`, `controllers/`, `services/`)

**The problem:** The model organizes by architectural *layer* instead of by *capability*, scattering one feature across every directory and naming packages for a role rather than a purpose. Go packages should be designed from the client's point of view: "If you cannot come up with a package name that's a meaningful prefix for the package's contents, the package abstraction boundary may be wrong" ([Package Names](https://go.dev/blog/package-names)) — and `models.Board` is a worse prefix than `chess.Board`.

```
WRONG — by layer; the "chess move" feature is smeared across four packages
models/move.go   controllers/move.go   services/move.go   repositories/move.go

RIGHT — by responsibility; a feature is cohesive inside one capability package
chess/           // chess.Board, chess.Move, chess.Game — one feature, one package
  board.go  move.go  game.go
storage/         // storage.Save, storage.Load
```

Layer splits also breed import cycles (see mistake 8), because layers reference each other in both directions.

*Source: [Go Blog — Package Names](https://go.dev/blog/package-names); [Google Best Practices — package size](https://google.github.io/styleguide/go/best-practices#package-size). Depth: `go-project-layout`.*

---

## 4. Fat `main` with all the logic (untestable)

**The problem:** The model writes the whole program inside `func main`. Because `package main` "cannot be imported" ([go help packages]), that logic can never be unit-tested or reused by a second command. The fix is a thin `main` that parses flags, wires dependencies, and delegates to an importable package — the shape the official guidance models, with server logic in `internal/` and the entry point in `cmd/` ([Layout](https://go.dev/doc/modules/layout)).

```go
// WRONG — logic trapped in main; no test can reach it
func main() {
	name := flag.String("name", "", "name to greet")
	flag.Parse()
	n := strings.TrimSpace(*name)
	if n == "" {
		n = "world"
	}
	fmt.Printf("Hello, %s!\n", n) // business rule lives here, untestable
}

// RIGHT — main wires; greeting.Message is an ordinary, table-tested function
func main() {
	name := flag.String("name", "", "name to greet")
	flag.Parse()
	fmt.Println(greeting.Message(*name))
}
```

*Source: [Organizing a Go module](https://go.dev/doc/modules/layout) (server logic in `internal`, command in `cmd`); [go help packages] (commands cannot be imported). Depth: `go-project-layout`; test structure: `go-testing-tabledriven`.*

---

## 5. Treating `golang-standards/project-layout` as official

**The problem:** The model cites the community `golang-standards/project-layout` repo as if it were a Go-team standard and reproduces its deep tree. It is not official, and the Go maintainers do not endorse it. The only authoritative layout document is [go.dev/doc/modules/layout](https://go.dev/doc/modules/layout), which is minimal and recommends starting flat. Applying the community repo's structure to a small project is the premature over-structuring of mistake 1.

```
WRONG — cargo-culted from a community repo onto a small service
api/  build/  configs/  deployments/  pkg/  internal/  scripts/  test/  web/

RIGHT — what the official doc actually shows for a mixed repo
go.mod
auth/            // importable package
cmd/prog/main.go // the binary
internal/        // private logic
```

*Source: [Organizing a Go module](https://go.dev/doc/modules/layout) (the authoritative source; it does not endorse a deep standard tree). Depth: `go-project-layout`.*

---

## 6. A package named for what it contains, not what it does

**The problem:** Beyond `util`, the model creates `types`, `models`, `interfaces`, or `api` packages that hold every declaration of a kind. These collapse under the same failure as `util`. "Don't use a single package for all your APIs ... Such packages suffer from the same problems as those named `util` or `common`, growing without bound, providing no guidance to users, accumulating dependencies, and colliding with other imports" ([Package Names](https://go.dev/blog/package-names)).

```
WRONG — a kitchen-drawer "types" package; caller reads types.Order, types.User
types/
  order.go  user.go  invoice.go

RIGHT — the type lives with its behavior, named by domain
order/    // order.Order + its methods
user/     // user.User + its methods
```

*Source: [Go Blog — Package Names](https://go.dev/blog/package-names). Depth: `go-project-layout`; the name rule: `go-naming-and-style`.*

---

## 7. Not using `internal/` to hide an API you don't want to support

**The problem:** The model puts everything in importable top-level packages, so every helper becomes part of the module's public API the moment it is published — and every future refactor risks breaking an external importer. `internal/` is the compiler-enforced fix: "When the `go` command sees an import of a package with `internal` in its path, it verifies that the package doing the import is within the tree rooted at the parent of the `internal` directory" ([Go 1.4](https://go.dev/doc/go1.4#internalpackages)), and "Since other projects cannot import code from our `internal` directory, we're free to refactor its API ... without breaking external users" ([Layout](https://go.dev/doc/modules/layout)).

```
WRONG — implementation detail is publicly importable; now you must keep it stable
example.com/proj/
  store/store.go   // anyone can import example.com/proj/store

RIGHT — private to the module; refactor freely, external code cannot bind to it
example.com/proj/
  internal/store/store.go   // import fails from any other module
```

A second module importing the `internal` package fails to build:
`use of internal package example.com/proj/internal/store not allowed`.

*Source: [Go 1.4 — Internal packages](https://go.dev/doc/go1.4#internalpackages); [Organizing a Go module](https://go.dev/doc/modules/layout). Depth: `go-project-layout`; module boundary: `go-modules-and-versioning`.*

---

## 8. An import cycle from a wrong package boundary

**The problem:** The model draws boundaries that make two packages depend on each other — `service` imports `model`, `model` imports `service` — and Go rejects the build, because the language forbids import cycles. The compile error is not an obstacle to work around with a third "shared" package; it is the compiler reporting that the boundary is in the wrong place. The usual cure is a consumer-side interface (the user declares the small interface it needs) so the dependency points one way, or merging two packages that "must import each other to be used at all" ([Google Best Practices — package size](https://google.github.io/styleguide/go/best-practices#package-size)).

```
WRONG — mutual dependency; does not compile
package order   // import "example.com/app/payment"
package payment // import "example.com/app/order"   -> import cycle not allowed

RIGHT — payment depends on a small interface it declares; order implements it
package payment
type Charger interface{ Charge(amount int) error } // consumer-side interface
// order imports payment and satisfies Charger; payment imports nothing from order
```

*Source: [Go spec — import cycles forbidden](https://go.dev/ref/spec#Import_declarations); [Google Best Practices](https://google.github.io/styleguide/go/best-practices#package-size). Depth: `go-interfaces` (consumer-side placement); boundary: `go-project-layout`.*

---

## 9. Stutter — repeating the package name in the type, or a redundant wrapper package

**The problem:** The model names a type `ChessBoard` in package `chess` (caller reads `chess.ChessBoard`) or wraps a single `Client` type in a `client` package so callers write `client.Client`. The package qualifier already carries the word. "Since client code uses the package name as a prefix when referring to the package contents, the names for those contents need not repeat the package name" ([Package Names](https://go.dev/blog/package-names)); the `bufio` reader "is called `Reader`, not `BufReader`, because users see it as `bufio.Reader`" ([Effective Go](https://go.dev/doc/effective_go#package-names)).

```
WRONG — caller reads chess.ChessBoard, client.Client
package chess;  type ChessBoard struct{}
package client; type Client struct{}

RIGHT — caller reads chess.Board; fold a lone Client into the package it belongs to
package chess;  type Board struct{}
// a single Client type rarely needs its own package — put it with what it serves
```

This is the structural side of stutter; the identifier-naming rule is owned by `go-naming-and-style`.

*Source: [Go Blog — Package Names](https://go.dev/blog/package-names); [Effective Go — Package names](https://go.dev/doc/effective_go#package-names). Depth: `go-naming-and-style` (the name); `go-project-layout` (the redundant package).*

---

## 10. Reaching for `pkg/` by reflex

**The problem:** The model creates a top-level `pkg/` directory for exported code because it saw it in another repo. The official layout document never mentions `pkg/`; it uses the module root, `cmd/`, and `internal/`. A `pkg/` segment adds an import-path level (`example.com/proj/pkg/foo` vs `example.com/proj/foo`) and a directory with no enforcement benefit — unlike `internal/`, which actually restricts imports.

```
WRONG — pkg/ adds a level for no benefit; the import path gets longer
example.com/proj/
  pkg/foo/foo.go   // import "example.com/proj/pkg/foo"

RIGHT — exported package at the module root; private code under internal/
example.com/proj/
  foo/foo.go       // import "example.com/proj/foo"
  internal/bar/bar.go
```

When asked "do I need a `pkg/` folder?", the answer is almost always no — start flat per [go.dev/doc/modules/layout].

*Source: [Organizing a Go module](https://go.dev/doc/modules/layout) (uses root, `cmd/`, `internal/` — not `pkg/`). Depth: `go-project-layout`.*
