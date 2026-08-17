# Common Go Context Mistakes
## Contents

- [1. Storing ctx in a struct field](#1-storing-ctx-in-a-struct-field)
- [2. ctx is not the first parameter](#2-ctx-is-not-the-first-parameter)
- [3. Forgetting defer cancel() — the leak go vet catches](#3-forgetting-defer-cancel-the-leak-go-vet-catches)
- [4. Skipping cancel() on the timeout variants "because it expires anyway"](#4-skipping-cancel-on-the-timeout-variants-because-it-expires-anyway)
- [5. context.WithValue for optional/required function parameters](#5-contextwithvalue-for-optionalrequired-function-parameters)
- [6. A string (or other exported) key for WithValue — collisions](#6-a-string-or-other-exported-key-for-withvalue-collisions)
- [7. Passing a nil Context](#7-passing-a-nil-context)
- [8. Minting a fresh context.Background() deep in the call chain](#8-minting-a-fresh-contextbackground-deep-in-the-call-chain)
- [9. Ignoring ctx.Done() in a long loop](#9-ignoring-ctxdone-in-a-long-loop)
- [10. String-matching the cancellation error instead of errors.Is](#10-string-matching-the-cancellation-error-instead-of-errorsis)


Anti-patterns in LLM-generated Go context handling, each with wrong/right code and a primary-source
citation. The policy root (`go-idiomatic-discipline`) bans the goroutine you can't stop; this file
holds the depth for `ctx` placement, derivation/cancellation, and value discipline. RIGHT examples are
taken from a module that builds clean under `gofmt`, `go vet` (no `lostcancel`), and `go test` on Go 1.26.

---

## 1. Storing `ctx` in a struct field

**The problem:** The model stashes a `context.Context` in a struct so it doesn't have to thread it through methods. This freezes one request's scope onto every later call and hides lifetime from callers — they can no longer set a per-call deadline or cancellation. "Do not store Contexts inside a struct type; instead, pass a Context explicitly to each function that needs it" ([context docs](https://pkg.go.dev/context)); storing it "obscure[s] lifetime to the callers, or worse intermingle[s] two scopes together in unpredictable ways" ([Contexts and structs](https://go.dev/blog/context-and-structs)).

```go
// WRONG — the ctx that built the worker now binds every Do call forever
type Worker struct {
	ctx context.Context
}
func (w *Worker) Do() error { return run(w.ctx) }

// RIGHT — ctx is a per-call parameter; each caller controls its own scope
type Worker struct{}
func (w *Worker) Do(ctx context.Context) error { return run(ctx) }
```

*Source: [context docs](https://pkg.go.dev/context); [Contexts and structs](https://go.dev/blog/context-and-structs); [Google Style Guide](https://google.github.io/styleguide/go/decisions#contexts). Depth: this skill, §1.*

---

## 2. `ctx` is not the first parameter

**The problem:** The model puts `ctx` after the "real" arguments, or in the middle, breaking the universal Go calling convention that lets a reader spot a cancellable call at a glance. "The Context should be the first parameter, typically named ctx" ([context docs](https://pkg.go.dev/context)); "When passed to a function or method, `context.Context` is always the first parameter" ([Google Style Guide](https://google.github.io/styleguide/go/decisions#contexts)).

```go
// WRONG — ctx buried after the payload (and misnamed)
func Upload(data []byte, c context.Context) error

// RIGHT — ctx first, named ctx
func Upload(ctx context.Context, data []byte) error
```

*Source: [context docs](https://pkg.go.dev/context); [Google Style Guide](https://google.github.io/styleguide/go/decisions#contexts). Depth: this skill, §1.*

---

## 3. Forgetting `defer cancel()` — the leak `go vet` catches

**The problem:** The model derives a `WithCancel`/`WithTimeout`/`WithDeadline` child and discards the `cancel` into `_`, or never calls it. The child (and the timer behind a timeout) leaks until the parent is canceled. "Failing to call the CancelFunc leaks the child and its children until the parent is canceled" ([context docs](https://pkg.go.dev/context)). `go vet`'s `lostcancel` analyzer reports this as *"the cancel function returned by context.WithTimeout should be called, not discarded, to avoid a context leak."*

```go
// WRONG — cancel discarded; vet's lostcancel flags it; the timer leaks
ctx, _ := context.WithTimeout(parent, 5*time.Second)
return fetch(ctx)

// RIGHT — defer cancel() on the next line; passes go vet clean
ctx, cancel := context.WithTimeout(parent, 5*time.Second)
defer cancel()
return fetch(ctx)
```

*Source: [context docs](https://pkg.go.dev/context); `go vet` lostcancel. Depth: this skill, §3.*

---

## 4. Skipping `cancel()` on the timeout variants "because it expires anyway"

**The problem:** The model reasons that a `WithTimeout` context cancels itself when the deadline passes, so calling `cancel` is pointless. But on the *success* path the deadline has not passed, so the resources stay live until the parent dies — and `lostcancel` still flags the discarded function. Call `cancel` unconditionally; it is a no-op if cancellation already fired and releases resources early otherwise.

```go
// WRONG — relying on the deadline; on the happy path the timer lingers
ctx, _ := context.WithTimeout(parent, time.Minute)
res, err := query(ctx) // returns in 2ms; the minute-long timer is still pending
return res, err

// RIGHT — cancel as soon as the work is done, success or failure
ctx, cancel := context.WithTimeout(parent, time.Minute)
defer cancel()
return query(ctx)
```

*Source: [context docs](https://pkg.go.dev/context). Depth: this skill, §3.*

---

## 5. `context.WithValue` for optional/required function parameters

**The problem:** The model passes a function's actual inputs (page size, a flag, a dependency) through the context instead of as parameters, making the call's real contract invisible and untype-checked. "Use context Values only for request-scoped data that transits processes and APIs, not for passing optional parameters to functions" ([context docs](https://pkg.go.dev/context)).

```go
// WRONG — pageSize is an argument, not request-scoped data crossing a boundary
ctx = context.WithValue(ctx, pageSizeKey{}, 50)
results := list(ctx) // how would a reader know list() depends on a hidden value?

// RIGHT — it's a parameter; the signature states the dependency
results := list(ctx, 50)
```

*Source: [context docs](https://pkg.go.dev/context). Depth: this skill, §7.*

---

## 6. A `string` (or other exported) key for `WithValue` — collisions

**The problem:** The model uses a bare string like `"user"` as the value key. Any other package using the same string writes to the same slot, silently clobbering the value. "The provided key must be comparable and should not be of type string or any other built-in type to avoid collisions ... packages should define keys as an unexported type" ([context docs](https://pkg.go.dev/context)).

```go
// WRONG — every package's "requestID" string is the same key
ctx = context.WithValue(ctx, "requestID", id)
v := ctx.Value("requestID") // could be some other package's value

// RIGHT — an unexported key type no other package can name
type requestIDKey struct{}
ctx = context.WithValue(ctx, requestIDKey{}, id)
v := ctx.Value(requestIDKey{}) // collision-proof
```

*Source: [context docs](https://pkg.go.dev/context). Depth: this skill, §7.*

---

## 7. Passing a `nil` Context

**The problem:** The model passes `nil` where a `context.Context` is expected (often to "fill in" a signature), risking a nil-dereference panic the moment something reads `Done()` or `Err()`. "Do not pass a nil Context, even if a function permits it. Pass context.TODO if you are unsure about which Context to use" ([context docs](https://pkg.go.dev/context)).

```go
// WRONG — nil context; a downstream ctx.Done() panics
result, err := process(nil, req)

// RIGHT — TODO marks "no ctx threaded here yet" without risking a nil deref
result, err := process(context.TODO(), req)
```

*Source: [context docs](https://pkg.go.dev/context). Depth: this skill, §2.*

---

## 8. Minting a fresh `context.Background()` deep in the call chain

**The problem:** Instead of accepting and threading the caller's context, the model calls `context.Background()` (or `context.TODO()`) inside a handler or library function. This severs the incoming deadline and cancellation — the caller can no longer stop the work. `context.Background()` "should primarily be used in entrypoint functions (like `main` or `init`), not in library code mid-callchain" ([Google Style Guide](https://google.github.io/styleguide/go/decisions#contexts)).

```go
// WRONG — discards the request's deadline/cancellation by starting a new root
func (s *Service) Handle(req *Request) error {
	return s.store.Save(context.Background(), req) // caller can never cancel this
}

// RIGHT — accept ctx and pass it down
func (s *Service) Handle(ctx context.Context, req *Request) error {
	return s.store.Save(ctx, req)
}
```

*Source: [Google Style Guide](https://google.github.io/styleguide/go/decisions#contexts); [Contexts and structs](https://go.dev/blog/context-and-structs). Depth: this skill, §2.*

---

## 9. Ignoring `ctx.Done()` in a long loop

**The problem:** The model holds a context but never checks it, so a long loop or stream keeps running for seconds after the caller has cancelled or the deadline has passed — wasted work and a goroutine that won't quit. The `Done` channel signals "the functions should abandon their work and return" ([Go blog: Context](https://go.dev/blog/context)).

```go
// WRONG — runs to completion even after cancellation
func sumAll(ctx context.Context, items []int) int {
	total := 0
	for _, n := range items { // never consults ctx
		total += expensive(n)
	}
	return total
}

// RIGHT — bail out the moment the context is done
func sumAll(ctx context.Context, items []int) (int, error) {
	total := 0
	for _, n := range items {
		select {
		case <-ctx.Done():
			return 0, ctx.Err()
		default:
		}
		total += expensive(n)
	}
	return total, nil
}
```

*Source: [Go blog: Context](https://go.dev/blog/context); [context docs](https://pkg.go.dev/context). Depth: this skill, §4.*

---

## 10. String-matching the cancellation error instead of `errors.Is`

**The problem:** The model branches on `err.Error() == "context deadline exceeded"`. `Canceled` and `DeadlineExceeded` are sentinel values meant to be matched through the wrap chain; a string compare breaks the instant the error is wrapped with `%w`. "DeadlineExceeded is the error returned by Context.Err when the context is canceled due to its deadline passing" ([context docs](https://pkg.go.dev/context)) — match the value.

```go
// WRONG — brittle; any %w wrap or reword defeats it
if err.Error() == "context deadline exceeded" {
	retry()
}

// RIGHT — match the sentinel anywhere in the chain
if errors.Is(err, context.DeadlineExceeded) {
	retry()
}
```

*Source: [context docs](https://pkg.go.dev/context). Depth: this skill, §8; full errors.Is/As discipline owned by `go-error-handling`.*
