# Common Defer / Panic / Recover Mistakes
## Contents

- [1. defer Close() inside a loop (leaking handles)](#1-defer-close-inside-a-loop-leaking-handles)
- [2. Assuming deferred arguments evaluate at function exit](#2-assuming-deferred-arguments-evaluate-at-function-exit)
- [3. recover called outside a deferred function](#3-recover-called-outside-a-deferred-function)
- [4. panic for an ordinary, recoverable failure](#4-panic-for-an-ordinary-recoverable-failure)
- [5. recover that swallows the panic silently](#5-recover-that-swallows-the-panic-silently)
- [6. Deferring Close before checking the error that created the resource](#6-deferring-close-before-checking-the-error-that-created-the-resource)
- [7. Expecting one goroutine's recover to catch another's panic](#7-expecting-one-goroutines-recover-to-catch-anothers-panic)
- [8. Avoiding defer for "performance" in ordinary code](#8-avoiding-defer-for-performance-in-ordinary-code)


Anti-patterns in LLM-generated Go around `defer`, `panic`, and `recover`, each with wrong/right code and a primary-source citation. The policy root is `go-idiomatic-discipline`; ordinary error-as-value handling is owned by `go-error-handling`.

---

## 1. `defer Close()` inside a loop (leaking handles)

**The problem:** The model defers `Close` (or `Unlock`, or `cancel`) inside a `for` loop expecting per-iteration cleanup. `defer` fires at **function** return, not loop-iteration end, so every handle stays open until the whole function returns. Over a large input this exhausts file descriptors or connections. Extract the body into its own function so each `defer` fires per item, or close explicitly in the loop.

```go
// WRONG — every f stays open until processAll returns
func processAll(names []string) error {
	for _, name := range names {
		f, err := os.Open(name)
		if err != nil {
			return err
		}
		defer f.Close() // accumulates; does not close at end of iteration
		use(f)
	}
	return nil
}

// RIGHT — extract a function so defer fires once per item
func processAll(names []string) error {
	for _, name := range names {
		if err := processOne(name); err != nil {
			return err
		}
	}
	return nil
}

func processOne(name string) error {
	f, err := os.Open(name)
	if err != nil {
		return err
	}
	defer f.Close() // fires at processOne's return
	use(f)
	return nil
}
```

*Source: [Effective Go — Defer](https://go.dev/doc/effective_go) (defer runs when the surrounding function returns). Depth: `go-error-handling` for the Close-error idiom.*

---

## 2. Assuming deferred arguments evaluate at function exit

**The problem:** The model defers a call with an argument expression and expects that expression to read its *final* value at return. But "A deferred function's arguments are evaluated when the defer statement is evaluated" ([Go blog](https://go.dev/blog/defer-panic-and-recover)) — the argument is snapshotted at the `defer` line. To defer an expression that must read the value at return time, defer a closure.

```go
// WRONG — time.Since(start) runs at the defer statement, logging ~0
func handle() {
	start := time.Now()
	defer log.Printf("took %v", time.Since(start))
	doWork()
}

// RIGHT — the closure body runs at return, reading start then
func handle() {
	start := time.Now()
	defer func() { log.Printf("took %v", time.Since(start)) }()
	doWork()
}
```

*Source: [Defer, Panic, and Recover (Go blog)](https://go.dev/blog/defer-panic-and-recover). Depth: this skill, Section 3.*

---

## 3. `recover` called outside a deferred function

**The problem:** The model calls `recover` directly in the function body (or in a helper that is not itself deferred), expecting it to catch a panic. "During normal execution, a call to recover will return nil and have no other effect" ([Go blog](https://go.dev/blog/defer-panic-and-recover)). Only a `recover` inside a deferred function, while a panic is unwinding, does anything.

```go
// WRONG — recover here always returns nil; the panic is not caught
func guard(fn func()) {
	if r := recover(); r != nil {
		log.Println(r)
	}
	fn() // a panic in fn unwinds past this function uncaught
}

// RIGHT — recover inside a deferred func
func guard(fn func()) {
	defer func() {
		if r := recover(); r != nil {
			log.Println(r)
		}
	}()
	fn()
}
```

*Source: [Defer, Panic, and Recover (Go blog)](https://go.dev/blog/defer-panic-and-recover). Depth: this skill, Section 6.*

---

## 4. `panic` for an ordinary, recoverable failure

**The problem:** Coming from exception languages, the model panics on foreseeable failure — bad input, a missing file, a failed lookup — that the caller could reasonably handle. In Go that is an `error`. "Don't use panic for normal error handling. Use error and multiple return values" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#dont-panic)).

```go
// WRONG — a malformed user-supplied value crashes the process
func mustParse(s string) int {
	n, err := strconv.Atoi(s)
	if err != nil {
		panic(err)
	}
	return n
}

// RIGHT — return the error; let the caller decide
func parse(s string) (int, error) {
	n, err := strconv.Atoi(s)
	if err != nil {
		return 0, fmt.Errorf("invalid number %q: %w", s, err)
	}
	return n, nil
}
```

*Source: [CodeReviewComments — Don't Panic](https://go.dev/wiki/CodeReviewComments#dont-panic); [Google Go Style Guide](https://google.github.io/styleguide/go/decisions#dont-panic). Depth: `go-error-handling`.*

---

## 5. `recover` that swallows the panic silently

**The problem:** The model adds `defer func(){ recover() }()` to "make the function safe," discarding the recovered value with no log and no re-raise. The crash is gone but so is every trace of the bug — corrupted state continues silently. A boundary `recover` must either turn the panic into a meaningful error (and log it) or re-panic what it cannot handle.

```go
// WRONG — the panic vanishes; the bug is now an invisible corrupt state
func work(fn func()) {
	defer func() { recover() }()
	fn()
}

// RIGHT — convert known panics to errors; re-raise the rest
func work(fn func()) (err error) {
	defer func() {
		if r := recover(); r != nil {
			if e, ok := r.(error); ok {
				err = fmt.Errorf("recovered: %w", e)
				return
			}
			panic(r) // not something we can handle — re-raise with the stack
		}
	}()
	fn()
	return nil
}
```

*Source: [Defer, Panic, and Recover (Go blog)](https://go.dev/blog/defer-panic-and-recover) (recover captures the value given to panic); [Effective Go](https://go.dev/doc/effective_go). Depth: this skill, Section 6.*

---

## 6. Deferring `Close` before checking the error that created the resource

**The problem:** The model writes `defer f.Close()` before checking the `err` from the `Open`/`Dial`/`New` that produced `f`. On failure `f` is nil (or invalid), so the deferred `Close` dereferences nil and panics — masking the original error. Always check the constructor's error first; defer only after you know the resource is valid.

```go
// WRONG — on error f is nil; defer f.Close() panics on nil dereference
func read(path string) error {
	f, err := os.Open(path)
	defer f.Close()
	if err != nil {
		return err // never reached cleanly; the deferred Close panics
	}
	return use(f)
}

// RIGHT — check err, return on failure, then defer
func read(path string) error {
	f, err := os.Open(path)
	if err != nil {
		return fmt.Errorf("opening %s: %w", path, err)
	}
	defer f.Close()
	return use(f)
}
```

*Source: [Effective Go — Defer](https://go.dev/doc/effective_go) (defer the Close after a successful open). Depth: `go-error-handling`.*

---

## 7. Expecting one goroutine's `recover` to catch another's panic

**The problem:** The model wraps a function in a deferred `recover`, then spawns work with `go` inside it, assuming the recover protects the goroutine. It does not: a deferred `recover` only catches a panic unwinding *its own* goroutine. A panic in a spawned goroutine with no `recover` of its own crashes the entire process. Each goroutine you own needs its own deferred recover at its top.

```go
// WRONG — the recover runs in the parent goroutine; a panic in the child kills the process
func run(jobs []Job) {
	defer func() { recover() }()
	for _, j := range jobs {
		go j.Do() // if Do panics, no recover on this stack catches it
	}
}

// RIGHT — recover at the top of each goroutine you own
func run(jobs []Job) {
	for _, j := range jobs {
		go func(j Job) {
			defer func() {
				if r := recover(); r != nil {
					log.Printf("job %v panicked: %v", j, r)
				}
			}()
			j.Do()
		}(j)
	}
}
```

*Source: [Defer, Panic, and Recover (Go blog)](https://go.dev/blog/defer-panic-and-recover) ("regains control of a panicking goroutine" — its own); [Effective Go](https://go.dev/doc/effective_go) (per-goroutine safelyDo). Depth: `go-concurrency-goroutines`.*

---

## 8. Avoiding `defer` for "performance" in ordinary code

**The problem:** The model hand-writes cleanup at every return path to avoid `defer`'s supposed cost, multiplying the chance of a missed `Unlock`/`Close` on some branch. Since Go 1.14's open-coded defers the overhead is negligible. "This release improves the performance of most uses of `defer` to incur almost zero overhead compared to calling the deferred function directly" ([Go 1.14](https://go.dev/doc/go1.14)). Use `defer`; the only real exception is a measured nanosecond-scale hot loop.

```go
// WRONG — manual unlock on every path; one missed return deadlocks
func (c *Cache) Get(k string) (V, bool) {
	c.mu.Lock()
	v, ok := c.m[k]
	if !ok {
		c.mu.Unlock()
		return zero, false
	}
	c.mu.Unlock()
	return v, true
}

// RIGHT — defer once; correct on every return path
func (c *Cache) Get(k string) (V, bool) {
	c.mu.Lock()
	defer c.mu.Unlock()
	v, ok := c.m[k]
	return v, ok
}
```

*Source: [Go 1.14 Release Notes](https://go.dev/doc/go1.14); [Uber Go Style Guide — Defer to Clean Up](https://github.com/uber-go/guide/blob/master/style.md#defer-to-clean-up). Depth: this skill, Section 4.*
