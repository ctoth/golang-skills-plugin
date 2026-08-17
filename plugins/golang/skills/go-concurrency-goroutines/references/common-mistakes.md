# Common Go Goroutine-Lifetime Mistakes
## Contents

- [1. Leaked goroutine: an unbuffered send nobody will receive](#1-leaked-goroutine-an-unbuffered-send-nobody-will-receive)
- [2. WaitGroup.Add inside the goroutine](#2-waitgroupadd-inside-the-goroutine)
- [3. Spawning a goroutine inside a library](#3-spawning-a-goroutine-inside-a-library)
- [4. Fire-and-forget: go doWork() with nothing waiting](#4-fire-and-forget-go-dowork-with-nothing-waiting)
- [5. Ignoring errgroup's returned error](#5-ignoring-errgroups-returned-error)
- [6. Not propagating cancellation: workers that ignore ctx.Done()](#6-not-propagating-cancellation-workers-that-ignore-ctxdone)
- [7. Unbounded goroutine-per-item](#7-unbounded-goroutine-per-item)
- [8. Pre-1.22 loop-variable capture (and assuming the bug in 1.22+)](#8-pre-122-loop-variable-capture-and-assuming-the-bug-in-122)
- [9. A panic in a goroutine taking down the whole process](#9-a-panic-in-a-goroutine-taking-down-the-whole-process)
- [10. Copying a WaitGroup (or passing it by value)](#10-copying-a-waitgroup-or-passing-it-by-value)


Anti-patterns in LLM-generated Go concurrency, each with wrong/right code and a primary-source
citation. The policy root (`go-idiomatic-discipline`) bans the leaked goroutine; this file holds the
depth for the lifetime, `WaitGroup`, and `errgroup` rules. RIGHT examples are taken from a module that
builds clean under `gofmt`, `go vet`, and `go test` on Go 1.26 (real `golang.org/x/sync/errgroup`).

---

## 1. Leaked goroutine: an unbuffered send nobody will receive

**The problem:** The model spawns a goroutine that sends one value on an unbuffered channel and assumes someone receives every value. If the caller returns early — a timeout, an error, the first result is enough — the receiver is gone and the sender blocks on `out <-` forever. The goroutine is never collected: "Goroutines are not garbage collected; they must exit on their own" ([Pipelines](https://go.dev/blog/pipelines)). Under load this is a steady memory climb to OOM.

```go
// WRONG — if the caller stops receiving after the first result, every other
// sender blocks forever on `out <-` and leaks
func fanOut(queries []string) <-chan Result {
	out := make(chan Result)
	for _, q := range queries {
		go func() { out <- run(q) }()
	}
	return out
}

// RIGHT — give the sender an escape: a cancellable context (or enough buffer)
func fanOut(ctx context.Context, queries []string) <-chan Result {
	out := make(chan Result)
	for _, q := range queries {
		go func() {
			select {
			case out <- run(q):
			case <-ctx.Done(): // abandon the send instead of blocking forever
			}
		}()
	}
	return out
}
```

*Source: [Pipelines](https://go.dev/blog/pipelines); [Google Decisions — Goroutine Lifetimes](https://google.github.io/styleguide/go/decisions#goroutine-lifetimes). Depth: this skill, §2.*

---

## 2. `WaitGroup.Add` inside the goroutine

**The problem:** The model calls `wg.Add(1)` *inside* the goroutine instead of before the `go` statement. `Add` now races with `Wait`: the scheduler may run `wg.Wait()` before any goroutine has incremented the counter, so `Wait` sees zero and returns immediately while the goroutines are still running. "Calls with a positive delta that occur when the counter is zero must happen before a Wait ... Typically this means the calls to Add should execute before the statement creating the goroutine" ([pkg.go.dev/sync](https://pkg.go.dev/sync#WaitGroup.Add)). Go 1.25's `go vet` `waitgroup` analyzer "reports misplaced calls to `sync.WaitGroup.Add`" ([Go 1.25](https://go.dev/doc/go1.25)).

```go
// WRONG — Add inside the goroutine: Wait can return before they register
for _, t := range tasks {
	go func() {
		wg.Add(1)
		defer wg.Done()
		t.run()
	}()
}
wg.Wait()

// RIGHT — Add before the go (or use wg.Go in 1.25+, which can't be misplaced)
for _, t := range tasks {
	wg.Add(1)
	go func() {
		defer wg.Done()
		t.run()
	}()
}
wg.Wait()
```

*Source: [pkg.go.dev/sync](https://pkg.go.dev/sync#WaitGroup.Add); [Go 1.25 release notes](https://go.dev/doc/go1.25). Depth: this skill, §3.*

---

## 3. Spawning a goroutine inside a library

**The problem:** The model writes a library method that starts a background goroutine the caller cannot see, wait for, or stop. The caller can never *remove* that concurrency. "Prefer synchronous functions ... Synchronous functions keep goroutines localized within a call, making it easier to reason about their lifetimes and avoid leaks and data races" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#synchronous-functions)).

```go
// WRONG — the library owns a goroutine with no exit and no handle
func (c *Client) Warm(keys []string) {
	go func() {
		for _, k := range keys {
			c.cache.Load(k) // who stops this? who knows when it's done?
		}
	}()
}

// RIGHT — synchronous; the caller adds concurrency if it wants it
func (c *Client) Warm(ctx context.Context, keys []string) error {
	for _, k := range keys {
		if err := c.cache.Load(ctx, k); err != nil {
			return err
		}
	}
	return nil
}
```

*Source: [CodeReviewComments — Synchronous Functions](https://go.dev/wiki/CodeReviewComments#synchronous-functions). Depth: this skill, §5.*

---

## 4. Fire-and-forget: `go doWork()` with nothing waiting

**The problem:** The model launches `go doWork()` and the function returns. Nobody waits for it, so its result and error vanish, and if the program exits first the work silently never happens. "When you spawn goroutines, make it clear when or whether they exit" ([Google Decisions](https://google.github.io/styleguide/go/decisions#goroutine-lifetimes)). A goroutine with no waiter is a goroutine whose completion you cannot depend on.

```go
// WRONG — fire-and-forget: error dropped, completion unobservable
func handle(req Request) {
	go writeAudit(req) // if main returns first, this may never run
	respond(req)
}

// RIGHT — own the lifetime: wait for it (and capture its error)
func handle(ctx context.Context, req Request) error {
	var wg sync.WaitGroup
	var auditErr error
	wg.Go(func() { auditErr = writeAudit(ctx, req) }) // Go 1.25
	respond(req)
	wg.Wait()
	return auditErr
}
```

*Source: [Google Decisions — Goroutine Lifetimes](https://google.github.io/styleguide/go/decisions#goroutine-lifetimes). Depth: this skill, §1.*

---

## 5. Ignoring `errgroup`'s returned error

**The problem:** The model runs an `errgroup`, calls `g.Wait()`, and discards the result — or never calls `Wait` at all. Every worker's failure is thrown away. "Wait blocks until all function calls from the Go method have returned, then returns the first non-nil error (if any) from them" ([errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup)). Dropping that return is the concurrent version of `_ = err`.

```go
// WRONG — the first error is computed and then discarded
g, ctx := errgroup.WithContext(ctx)
for _, u := range urls {
	g.Go(func() error { return fetch(ctx, u) })
}
g.Wait() // error dropped: failures are invisible

// RIGHT — check it and wrap it
if err := g.Wait(); err != nil {
	return fmt.Errorf("fetching urls: %w", err)
}
```

*Source: [pkg.go.dev/errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup); error-discard rule from [CodeReviewComments — Handle Errors](https://go.dev/wiki/CodeReviewComments#handle-errors). Depth: this skill, §4.*

---

## 6. Not propagating cancellation: workers that ignore `ctx.Done()`

**The problem:** The model uses `errgroup.WithContext` but the worker functions never check the context, so when one fails the others keep running to completion anyway. The cancellation is delivered — "the first goroutine in the group that returns a non-nil error will cancel the associated Context" ([errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup)) — but a worker that never selects on `ctx.Done()` cannot observe it.

```go
// WRONG — worker ignores ctx; first failure doesn't stop the siblings
g, ctx := errgroup.WithContext(ctx)
for _, job := range jobs {
	g.Go(func() error {
		return crunch(job) // no ctx: runs to the end even after a sibling fails
	})
}

// RIGHT — worker honors the group's context and returns early on cancel
g, ctx := errgroup.WithContext(ctx)
for _, job := range jobs {
	g.Go(func() error {
		select {
		case <-ctx.Done():
			return ctx.Err()
		default:
			return crunch(ctx, job) // and crunch itself checks ctx in its loop
		}
	})
}
```

*Source: [pkg.go.dev/errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup). Depth: this skill, §4; cancellation mechanics owned by `go-context`.*

---

## 7. Unbounded goroutine-per-item

**The problem:** The model writes `for _, item := range items { go work(item) }` over an unbounded input. With a large or attacker-controlled slice that is hundreds of thousands of goroutines scheduled at once, exhausting memory and the scheduler. Bound it: `SetLimit` "limits the number of active goroutines in this group to at most n" ([errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup)).

```go
// WRONG — one goroutine per item, no bound: falls over on large input
for _, item := range items {
	go work(item)
}

// RIGHT — a bounded pool: at most N alive at once
g, ctx := errgroup.WithContext(ctx)
g.SetLimit(runtime.GOMAXPROCS(0)) // or a measured constant
for _, item := range items {
	g.Go(func() error { return work(ctx, item) })
}
return g.Wait()
```

*Source: [pkg.go.dev/errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup). Depth: this skill, §4.*

---

## 8. Pre-1.22 loop-variable capture (and assuming the bug in 1.22+)

**The problem:** Two opposite errors. In a module declaring `go 1.21` or lower, the model captures the range variable directly in a goroutine closure — all goroutines share one variable and likely see the final element. Conversely, in a `go 1.22+` module the model adds a now-pointless `v := v` copy out of cargo-cult habit. "In Go 1.22, each iteration of the loop creates new variables, to avoid accidental sharing bugs" ([Go 1.22](https://go.dev/doc/go1.22)) — so the copy is required pre-1.22 and redundant after.

```go
// WRONG (module declares go 1.21 or lower) — all goroutines share one v
for _, v := range items {
	go func() { process(v) }() // likely processes the last item N times
}

// RIGHT (pre-1.22) — shadow the variable per iteration
for _, v := range items {
	v := v
	go func() { process(v) }()
}

// RIGHT (go 1.22+) — v is already per-iteration; the `v := v` copy is redundant
for _, v := range items {
	go func() { process(v) }()
}
```

*Source: [Go 1.22 release notes](https://go.dev/doc/go1.22). Depth: this skill, §6; version gating owned by `go-version-feature-map`.*

---

## 9. A panic in a goroutine taking down the whole process

**The problem:** The model spawns a goroutine running fallible work and assumes a `recover` elsewhere will catch a panic. An unrecovered panic in any goroutine crashes the entire program; `recover` only works on its own stack. `wg.Go`'s contract is explicit: "The function f must not panic" ([pkg.go.dev/sync](https://pkg.go.dev/sync#WaitGroup.Go)). A goroutine running risky work must recover at its own top frame.

```go
// WRONG — a panic in this goroutine kills the process; the outer recover is useless
func run(tasks []Task) {
	defer func() { recover() }() // does NOT catch panics in the goroutines below
	for _, t := range tasks {
		go t.Do() // if Do panics, the whole program aborts
	}
}

// RIGHT — recover at the goroutine boundary, convert to an error
g, _ := errgroup.WithContext(ctx)
for _, t := range tasks {
	g.Go(func() (err error) {
		defer func() {
			if r := recover(); r != nil {
				err = fmt.Errorf("task panicked: %v", r)
			}
		}()
		return t.Do()
	})
}
```

*Source: [pkg.go.dev/sync](https://pkg.go.dev/sync#WaitGroup.Go). Depth: this skill, §7; `recover` mechanics owned by `go-defer-panic-recover`.*

---

## 10. Copying a `WaitGroup` (or passing it by value)

**The problem:** The model passes a `sync.WaitGroup` by value to a helper, so the helper's `Done` decrements a *copy* and the original `Wait` never unblocks — a deadlock — or, the inverse, `Wait` runs on a counter the goroutines never touched. "A WaitGroup must not be copied after first use" ([pkg.go.dev/sync](https://pkg.go.dev/sync#WaitGroup)). Always pass the pointer.

```go
// WRONG — wg passed by value: worker's Done hits a copy; outer Wait hangs
func spawn(wg sync.WaitGroup, t Task) {
	defer wg.Done() // decrements a copy
	t.run()
}

// RIGHT — pass the pointer so there is one shared counter
func spawn(wg *sync.WaitGroup, t Task) {
	defer wg.Done()
	t.run()
}
```

*Source: [pkg.go.dev/sync](https://pkg.go.dev/sync#WaitGroup). Depth: this skill, §3; the copylocks vet check is owned by `go-sync-primitives`.*
