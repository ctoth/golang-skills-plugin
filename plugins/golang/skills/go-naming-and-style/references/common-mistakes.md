# Common Naming and Doc-Comment Mistakes
## Contents

- [1. Half-cased initialism (Url, Id, Http)](#1-half-cased-initialism-url-id-http)
- [2. Get prefix on a getter](#2-get-prefix-on-a-getter)
- [3. Underscores / SCREAMINGCASE in identifiers](#3-underscores-screamingcase-in-identifiers)
- [4. this / self / inconsistent receiver names](#4-this-self-inconsistent-receiver-names)
- [5. Stutter — the package name repeated in the identifier](#5-stutter-the-package-name-repeated-in-the-identifier)
- [6. util / common / helpers grab-bag package](#6-util-common-helpers-grab-bag-package)
- [7. Over-long name for a tiny scope (or too-short for a wide one)](#7-over-long-name-for-a-tiny-scope-or-too-short-for-a-wide-one)
- [8. Missing doc comment on an exported name](#8-missing-doc-comment-on-an-exported-name)
- [9. Doc comment that doesn't begin with the name (or echoes the code)](#9-doc-comment-that-doesnt-begin-with-the-name-or-echoes-the-code)
- [10. Breaking-change removal instead of Deprecated:; or a missing package comment](#10-breaking-change-removal-instead-of-deprecated-or-a-missing-package-comment)


Anti-patterns in LLM-generated Go naming and documentation, each with wrong/right code and a primary-source citation. Mistakes 1–7 are naming errors; mistakes 8–10 are doc-comment errors. The policy root is `go-idiomatic-discipline`; structural package decomposition is owned by `go-project-layout`.

---

## 1. Half-cased initialism (`Url`, `Id`, `Http`)

**The problem:** Trained on Java/C# casing, the model writes `parseUrl`, `userId`, `HttpClient` — capitalizing only the first letter of an initialism. In Go an initialism is one case unit. "URL should appear as URL or url ... never as Url. As an example: ServeHTTP not ServeHttp" and "write 'appID' instead of 'appId'" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#initialisms)).

```go
// WRONG — each initialism is half-cased
type HttpClient struct{}
func (c *HttpClient) parseUrl(s string) {}
var userId, apiKey string

// RIGHT — the whole initialism shares one case
type HTTPClient struct{}
func (c *HTTPClient) parseURL(s string) {}
var userID, apiKey string
```

*Source: [CodeReviewComments — Initialisms](https://go.dev/wiki/CodeReviewComments#initialisms); [Google Go Style Guide — Initialisms](https://google.github.io/styleguide/go/decisions#initialisms). Depth: `go-idiomatic-discipline`.*

---

## 2. `Get` prefix on a getter

**The problem:** The model ports the Java bean convention and writes `GetName`/`GetOwner`. Go reads a field with a method named for the field. "It's neither idiomatic nor necessary to put `Get` into the getter's name ... the getter method should be called `Owner` ... not `GetOwner`. A setter function, if needed, will likely be called `SetOwner`" ([Effective Go](https://go.dev/doc/effective_go#Getters)); "use `Counts` over `GetCounts`" ([Google Decisions](https://google.github.io/styleguide/go/decisions#getters)).

```go
// WRONG — Get prefix; reads as obj.GetOwner()
func (o *Order) GetOwner() string  { return o.owner }
func (o *Order) SetOwner(u string) { o.owner = u }

// RIGHT — getter is the noun; setter keeps Set
func (o *Order) Owner() string     { return o.owner }
func (o *Order) SetOwner(u string) { o.owner = u }
```

`Get` is fine only when the domain genuinely says "get" (an HTTP GET, a map-like `Get(key)` lookup that may miss).

*Source: [Effective Go — Getters](https://go.dev/doc/effective_go#Getters); [Google Go Style Guide — Getters](https://google.github.io/styleguide/go/decisions#getters). Depth: `go-idiomatic-discipline` (axis 1).*

---

## 3. Underscores / SCREAMING_CASE in identifiers

**The problem:** The model writes `max_length`, `MAX_LENGTH`, or `user_name`. Go uses case, not underscores, for multiword names, and case also controls export. "The convention in Go is to use `MixedCaps` or `mixedCaps` rather than underscores to write multiword names" ([Effective Go](https://go.dev/doc/effective_go#mixed-caps)); "an unexported constant is `maxLength` not `MaxLength` or `MAX_LENGTH`" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#mixed-caps)).

```go
// WRONG — underscores and a C-style constant
const MAX_RETRY_COUNT = 3
var default_timeout = 5 * time.Second
func parse_header(s string) {}

// RIGHT — MixedCaps/mixedCaps; case sets export
const maxRetryCount = 3            // unexported
var defaultTimeout = 5 * time.Second
func parseHeader(s string) {}
```

*Source: [Effective Go — MixedCaps](https://go.dev/doc/effective_go#mixed-caps); [CodeReviewComments — Mixed Caps](https://go.dev/wiki/CodeReviewComments#mixed-caps). Depth: `go-idiomatic-discipline`.*

---

## 4. `this` / `self` / inconsistent receiver names

**The problem:** The model uses `this` or `self` (an OO-language reflex), or names the receiver differently on each method. "Don't use generic names such as 'me', 'this' or 'self' ... In Go, the receiver of a method is just another parameter" and "Be consistent ... if you call the receiver 'c' in one method, don't call it 'cl' in another" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#receiver-names)).

```go
// WRONG — OO receiver, and the name changes per method
func (this *Client) Connect() error { return nil }
func (cl *Client) Close() error     { return nil }

// RIGHT — short, type-derived, identical everywhere
func (c *Client) Connect() error { return nil }
func (c *Client) Close() error   { return nil }
```

*Source: [CodeReviewComments — Receiver Names](https://go.dev/wiki/CodeReviewComments#receiver-names); [Google Go Style Guide — Receiver Names](https://google.github.io/styleguide/go/decisions#receiver-names). Depth: `go-naming-and-style`.*

---

## 5. Stutter — the package name repeated in the identifier

**The problem:** The model names a type `HTTPServer` in package `http`, so callers write `http.HTTPServer`. The package qualifier already carries that word. "the buffered reader type in the `bufio` package is called `Reader`, not `BufReader`, because users see it as `bufio.Reader`" ([Effective Go](https://go.dev/doc/effective_go#package-names)); "if you are in package chubby, you don't need type ChubbyFile ... Instead, name the type `File`" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#package-names)).

```go
// WRONG — caller reads server.ServerConfig, http.HTTPServer
package server
type ServerConfig struct{}

// RIGHT — caller reads server.Config — the package supplies "server"
package server
type Config struct{}
```

*Source: [Effective Go — Package names](https://go.dev/doc/effective_go#package-names); [CodeReviewComments — Package Names](https://go.dev/wiki/CodeReviewComments#package-names). Depth: `go-project-layout`.*

---

## 6. `util` / `common` / `helpers` grab-bag package

**The problem:** The model dumps unrelated helpers into a package named `util`, `common`, `base`, or `helpers`. The name tells a client nothing and the package grows without bound. "Avoid meaningless package names. Packages named `util`, `common`, or `misc` provide clients with no sense of what the package contains ... Over time, they accumulate dependencies" ([Go Blog — Package Names](https://go.dev/blog/package-names)); "Avoid uninformative package names like `util`, `utility`, `common`, `helper`, `model`, `testhelper`" ([Google Decisions](https://google.github.io/styleguide/go/decisions#package-names)).

```go
// WRONG — a bag of unrelated functions behind a meaningless name
package util
func ParseDuration(s string) (time.Duration, error) { /* ... */ }
func Slugify(s string) string                        { /* ... */ }

// RIGHT — name each package for its responsibility
package timeparse
func Duration(s string) (time.Duration, error) { /* ... */ }

package slug
func Make(s string) string { /* ... */ }
```

*Source: [Go Blog — Package Names](https://go.dev/blog/package-names); [Google Go Style Guide — Package Names](https://google.github.io/styleguide/go/decisions#package-names). Depth: `go-project-layout` (the structural cure).*

---

## 7. Over-long name for a tiny scope (or too-short for a wide one)

**The problem:** The model names a two-line loop index `sliceIndex` or a receiver `currentClient`, padding a name that lives three lines. Length should track scope. "Prefer `c` to `lineCount`. Prefer `i` to `sliceIndex`" and "the further from its declaration that a name is used, the more descriptive the name must be" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#variable-names)).

```go
// WRONG — verbose names for one-line lifetimes
for sliceIndex := range items {
	currentItem := items[sliceIndex]
	process(currentItem)
}

// RIGHT — short name for short life; the wider the scope, the more descriptive
for i := range items {
	process(items[i])
}
```

The same rule runs the other way: a package-level exported variable used far from its declaration earns a full, descriptive name, not `x`.

*Source: [CodeReviewComments — Variable Names](https://go.dev/wiki/CodeReviewComments#variable-names). Depth: `go-naming-and-style`.*

---

## 8. Missing doc comment on an exported name

**The problem:** The model exports a type or function with no doc comment, so pkg.go.dev shows a blank entry and `go doc` has nothing to print. "Every exported (capitalized) name should have a doc comment" ([Go Doc Comments](https://go.dev/doc/comment)); "All top-level, exported names should have doc comments" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#doc-comments)).

```go
// WRONG — exported, undocumented
func NewClient(addr string) *Client { return &Client{addr: addr} }

// RIGHT — a sentence beginning with the name, saying what the signature can't
// NewClient returns a Client that connects to addr. The returned Client is not
// safe for concurrent use until Connect has returned.
func NewClient(addr string) *Client { return &Client{addr: addr} }
```

*Source: [Go Doc Comments](https://go.dev/doc/comment); [CodeReviewComments — Doc Comments](https://go.dev/wiki/CodeReviewComments#doc-comments). Depth: `go-naming-and-style`.*

---

## 9. Doc comment that doesn't begin with the name (or echoes the code)

**The problem:** The model writes "This function parses ..." or "// returns the user" — not starting with the declared name, so the rendered doc reads wrong, and often just restating the signature. "These comments should be full sentences that begin with the name of the object being described" ([Google Decisions](https://google.github.io/styleguide/go/decisions#doc-comments)); doc comments "start with complete sentences naming the declared symbol" ([Go Doc Comments](https://go.dev/doc/comment)).

```go
// WRONG — doesn't start with the name; restates what the types already say
// this function takes a context and an id and returns a user and an error
func FetchUser(ctx context.Context, id string) (*User, error) { /* ... */ }

// RIGHT — begins with FetchUser; documents behavior the signature can't show
// FetchUser returns the user with the given id. It returns ErrNotFound if no
// such user exists.
func FetchUser(ctx context.Context, id string) (*User, error) { /* ... */ }
```

*Source: [Go Doc Comments](https://go.dev/doc/comment); [Google Go Style Guide — Doc Comments](https://google.github.io/styleguide/go/decisions#doc-comments). Depth: `go-naming-and-style`.*

---

## 10. Breaking-change removal instead of `Deprecated:`; or a missing package comment

**The problem:** To "clean up," the model deletes or renames an exported API, breaking every caller — when the convention is to keep it and mark it. "Paragraphs starting with `Deprecated:` are treated as deprecation notices" ([Go Doc Comments](https://go.dev/doc/comment)). A related miss: no package comment, or one duplicated across files. "Every package should have a package comment ... For multi-file packages, the package comment should only be in one source file" ([Go Doc Comments](https://go.dev/doc/comment)).

```go
// WRONG — silently removing the old name breaks every importer
// (OldName deleted; callers now fail to compile)

// RIGHT — keep it, mark it; tooling warns callers, nothing breaks
// Encode serializes v to JSON.
//
// Deprecated: Encode does not handle nil maps. Use Marshal instead.
func Encode(v any) ([]byte, error) { return Marshal(v) }
```

*Source: [Go Doc Comments](https://go.dev/doc/comment) (Deprecated convention, package comment in one file). Depth: `go-modules-and-versioning` (the API-compatibility policy behind deprecation).*
