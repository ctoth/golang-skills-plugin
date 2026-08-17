# Common Go Error-Handling Mistakes
## Contents

- [1. String-matching the error text instead of errors.Is](#1-string-matching-the-error-text-instead-of-errorsis)
- [2. %v where you needed %w — losing the chain](#2-v-where-you-needed-w-losing-the-chain)
- [3. Wrapping that leaks an internal type into your API](#3-wrapping-that-leaks-an-internal-type-into-your-api)
- [4. Capitalized or punctuated error message](#4-capitalized-or-punctuated-error-message)
- [5. "failed to" decoration chains](#5-failed-to-decoration-chains)
- [6. Log-and-return: handling the same error twice](#6-log-and-return-handling-the-same-error-twice)
- [7. Discarding an error with  (or ignoring a Close error)](#7-discarding-an-error-with-or-ignoring-a-close-error)
- [8. errors.As with a non-pointer (or wrong) target](#8-errorsas-with-a-non-pointer-or-wrong-target)
- [9. Comparing wrapped errors with ==](#9-comparing-wrapped-errors-with)
- [10. Sentinel proliferation — exporting errors nobody branches on](#10-sentinel-proliferation-exporting-errors-nobody-branches-on)


Anti-patterns in LLM-generated Go error handling, each with wrong/right code and a primary-source
citation. The policy root (`go-idiomatic-discipline`) bans the swallowed error; this file holds the
depth for the wrapping, inspection, and message rules. RIGHT examples are taken from a module that
builds clean under `gofmt`, `go vet`, and `go test` on Go 1.26.

---

## 1. String-matching the error text instead of `errors.Is`

**The problem:** The model inspects an error by comparing its rendered message — `err.Error() == "not found"`. The string is for humans; it changes the moment the error is wrapped, reworded, or localized, and the match silently breaks. Match the *value* through the chain: `errors.Is` "reports whether any error in err's tree matches target" ([pkg.go.dev/errors](https://pkg.go.dev/errors)).

```go
// WRONG — brittle; any wrap or reword (and any %w prefix) defeats the comparison
if err.Error() == "not found" {
	return defaultConfig()
}

// RIGHT — match the sentinel anywhere in the chain
if errors.Is(err, ErrNotFound) {
	return defaultConfig()
}
```

*Source: [Go 1.13 errors](https://go.dev/blog/go1.13-errors); [pkg.go.dev/errors](https://pkg.go.dev/errors). Depth: this skill, §2.*

---

## 2. `%v` where you needed `%w` — losing the chain

**The problem:** The model writes `fmt.Errorf("...: %v", err)` and then, three layers up, calls `errors.Is`/`errors.As` and gets no match. `%v` flattens the error into a string and drops it from the chain; only `%w` keeps it inspectable. "When this verb is present, the error returned by `fmt.Errorf` will have an `Unwrap` method returning the argument of `%w`" ([Go 1.13 errors](https://go.dev/blog/go1.13-errors)).

```go
// WRONG — %v: downstream errors.Is(err, ErrNotFound) is always false
return fmt.Errorf("loading config %s: %v", path, err)

// RIGHT — %w preserves the wrapped error for inspection
return fmt.Errorf("loading config %s: %w", path, err)
```

*Source: [Go 1.13 errors](https://go.dev/blog/go1.13-errors). Depth: this skill, §1.*

---

## 3. Wrapping that leaks an internal type into your API

**The problem:** The opposite of #2. The model wraps with `%w` reflexively, exposing an implementation-detail error (e.g. `sql.ErrNoRows` from a `database/sql` call) to callers. "Wrapping an error makes that error part of your API. If you don't want to commit to supporting that error as part of your API in the future, you shouldn't wrap the error" ([Go 1.13 errors](https://go.dev/blog/go1.13-errors)). At an abstraction boundary, `%v` is the deliberate choice.

```go
// WRONG — promises sql.ErrNoRows forever; switching DB libraries now breaks callers
func (s *Store) LookupUser(id int) (*User, error) {
	row := s.db.QueryRow(...)
	if err := row.Scan(&u); err != nil {
		return nil, fmt.Errorf("lookup user %d: %w", id, err) // leaks sql internals
	}
}

// RIGHT — %v hides the cause; expose your OWN sentinel if callers must branch
if errors.Is(err, sql.ErrNoRows) {
	return nil, fmt.Errorf("lookup user %d: %w", id, ErrUserNotFound)
}
return nil, fmt.Errorf("lookup user %d: %v", id, err)
```

*Source: [Go 1.13 errors](https://go.dev/blog/go1.13-errors); [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md#errors). Depth: this skill, §4.*

---

## 4. Capitalized or punctuated error message

**The problem:** The model writes `fmt.Errorf("Failed to open file.")`. Because errors are concatenated into larger context, a leading capital and trailing period produce a spurious mid-sentence capital and stray punctuation. "Error strings should not be capitalized ... or end with punctuation, since they are usually printed following other context" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#error-strings)).

```go
// WRONG — renders as "reading config: Failed to open file.: <cause>"
return fmt.Errorf("Failed to open file.: %w", err)

// RIGHT — lowercase, no period, no "failed to"
return fmt.Errorf("open %s: %w", path, err)
```

*Source: [CodeReviewComments — Error Strings](https://go.dev/wiki/CodeReviewComments#error-strings). Depth: this skill, §6.*

---

## 5. "failed to" decoration chains

**The problem:** Every layer prepends "failed to ...", so the final message reads `failed to x: failed to y: failed to create new store: <cause>`. The repetition states the obvious and buries the real context. "keep the context succinct by avoiding phrases like 'failed to', which state the obvious and pile up as the error percolates up through the stack" ([Uber](https://github.com/uber-go/guide/blob/master/style.md#errors)).

```go
// WRONG
return fmt.Errorf("failed to create new store: %w", err)

// RIGHT — terse; the chain reads "x: y: new store: <cause>"
return fmt.Errorf("new store: %w", err)
```

*Source: [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md#errors). Depth: this skill, §6.*

---

## 6. Log-and-return: handling the same error twice

**The problem:** The model logs an error *and* returns it. Each layer up the stack does the same, so one failure produces a wall of duplicate log lines and it is unclear who owns the failure. "If you return an error, it's usually better not to log it yourself but rather let the caller handle it" ([Google Style Guide](https://google.github.io/styleguide/go/best-practices#error-handling)).

```go
// WRONG — logged here and again at every caller
if err != nil {
	log.Printf("could not get user %q: %v", id, err)
	return err
}

// RIGHT — wrap and return; the top-level handler logs once
if err != nil {
	return fmt.Errorf("get user %q: %w", id, err)
}
```

*Source: [Google Style Guide](https://google.github.io/styleguide/go/best-practices#error-handling); [Uber](https://github.com/uber-go/guide/blob/master/style.md#errors). Depth: this skill, §7.*

---

## 7. Discarding an error with `_` (or ignoring a Close error)

**The problem:** The model drops the error with `_ =` to keep the line linear, or uses a bare `defer f.Close()` on a file it *wrote* — discarding a flush error that means the data never hit disk. "Do not discard errors using `_` variables. If a function returns an error, check it" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#handle-errors)).

```go
// WRONG — a write/flush failure on a written file is invisible
f, _ := os.Create(path)
defer f.Close()

// RIGHT — capture the Close error via a named return (see this skill, §8)
func writeFile(path string, data []byte) (err error) {
	f, err := os.Create(path)
	if err != nil {
		return fmt.Errorf("creating %s: %w", path, err)
	}
	defer func() {
		if cerr := f.Close(); cerr != nil && err == nil {
			err = fmt.Errorf("closing %s: %w", path, cerr)
		}
	}()
	// ... write ...
	return nil
}
```

*Source: [CodeReviewComments — Handle Errors](https://go.dev/wiki/CodeReviewComments#handle-errors). Depth: this skill, §8; policy root `go-idiomatic-discipline`.*

---

## 8. `errors.As` with a non-pointer (or wrong) target

**The problem:** The model passes the error value itself, or a typed value, to `errors.As` — `errors.As(err, ve)` or `errors.As(err, ValidationError{})`. `errors.As` "panics if target is not a non-nil pointer to either a type that implements error, or to any interface type" ([pkg.go.dev/errors](https://pkg.go.dev/errors)). The target is always the *address* of a variable of the error type.

```go
// WRONG — passing the value, not a pointer to it: runtime panic
var ve *ValidationError
if errors.As(err, ve) { ... }

// RIGHT — pass &ve; on match, ve is set to the found error
var ve *ValidationError
if errors.As(err, &ve) {
	log.Printf("bad field: %s", ve.Field)
}

// RIGHT (Go 1.26) — errors.AsType avoids the pointer-to-pointer entirely
if ve, ok := errors.AsType[*ValidationError](err); ok {
	log.Printf("bad field: %s", ve.Field)
}
```

*Source: [pkg.go.dev/errors](https://pkg.go.dev/errors); [Go 1.26 release notes](https://go.dev/doc/go1.26). Depth: this skill, §2.*

---

## 9. Comparing wrapped errors with `==`

**The problem:** The model checks `err == ErrNotFound`. The instant any layer wraps the sentinel with `%w`, the top-level value is a different error and `==` is false — even though the sentinel is right there in the chain. `errors.Is` exists precisely to walk the chain; `==` only matches the outermost value. "When operating on wrapped errors ... these functions consider all the errors in a chain" ([Go 1.13 errors](https://go.dev/blog/go1.13-errors)).

```go
// WRONG — false as soon as ErrNotFound is wrapped anywhere below the surface
if err == ErrNotFound { ... }

// RIGHT — matches the sentinel at any depth
if errors.Is(err, ErrNotFound) { ... }
```

*Source: [Go 1.13 errors](https://go.dev/blog/go1.13-errors). Depth: this skill, §2.*

---

## 10. Sentinel proliferation — exporting errors nobody branches on

**The problem:** The model creates an exported `ErrX` for every failure site "to be thorough." Every exported sentinel is a public-API promise: "if you export error variables or types from a package, they will become part of the public API of the package" ([Uber](https://github.com/uber-go/guide/blob/master/style.md#errors)). Most callers only need "did it fail?", so a plain `fmt.Errorf` is enough; reserve a sentinel for the rare error a caller actually matches on.

```go
// WRONG — a public sentinel for an error no caller ever inspects
var ErrConfigFileLine = errors.New("config file line")
return fmt.Errorf("parse line %d: %w", n, ErrConfigFileLine)

// RIGHT — dynamic context, no API commitment, since nobody branches on it
return fmt.Errorf("parse config line %d: %w", n, err)
```

*Source: [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md#errors); [Go 1.13 errors](https://go.dev/blog/go1.13-errors). Depth: this skill, §3.*
