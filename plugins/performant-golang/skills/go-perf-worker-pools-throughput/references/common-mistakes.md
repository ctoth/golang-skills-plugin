# Common Worker-Pool & Throughput Mistakes
## Contents

- [1. Unbounded goroutine-per-item fan-out](#1-unbounded-goroutine-per-item-fan-out)
- [2. An unconfigured errgroup mistaken for bounded](#2-an-unconfigured-errgroup-mistaken-for-bounded)
- [3. Sizing a CPU-bound pool far above GOMAXPROCS](#3-sizing-a-cpu-bound-pool-far-above-gomaxprocs)
- [4. Sizing an I/O-bound pool at GOMAXPROCS](#4-sizing-an-io-bound-pool-at-gomaxprocs)
- [5. One channel op per item on a hot path](#5-one-channel-op-per-item-on-a-hot-path)
- [6. Unbuffered-channel handoff ping-pong in a throughput pipeline](#6-unbuffered-channel-handoff-ping-pong-in-a-throughput-pipeline)
- [7. Unbounded queue — losing backpressure](#7-unbounded-queue-losing-backpressure)
- [8. Acquire without a deferred Release](#8-acquire-without-a-deferred-release)
- [9. Ignoring cancellation on the blocking acquire/send](#9-ignoring-cancellation-on-the-blocking-acquiresend)


Throughput anti-patterns in LLM-generated Go concurrency — the failures that show up when code that is
*correct* (no leaks, no races) is still slow or unstable under load: no ceiling on fan-out, a pool
sized by folklore, a queue whose per-item overhead dominates, or a missing backpressure signal. Each
has a wrong/right contrast and a primary-source citation. Channel/select *semantics* live in
`go-channels-select`; goroutine *lifetime/leaks* live in `go-concurrency-goroutines`; the
*measure-first* judgment lives in `go-perf-methodology`. RIGHT examples build clean under `gofmt`,
`go vet`, and `go test` on Go 1.26.

---

## 1. Unbounded goroutine-per-item fan-out

**The problem:** `go work(item)` inside a loop with no ceiling. Under a large input this allocates
stacks and captured data without limit and hammers every downstream resource at once — the Go blog
warns the goroutine-per-file shape "may allocate more memory than is available on the machine"
([Pipelines](https://go.dev/blog/pipelines)).

```go
// WRONG — N goroutines for N items; N is attacker/data controlled
for _, it := range items {
	go work(it) // no bound; memory and downstream load are unbounded
}

// RIGHT — a fixed bound; Go blocks once `limit` are active
g, ctx := errgroup.WithContext(ctx)
g.SetLimit(limit)
for _, it := range items {
	it := it
	g.Go(func() error { return work(ctx, it) })
}
err := g.Wait()
```

*Source: [Pipelines](https://go.dev/blog/pipelines) ("bounding the number of files read in parallel … a fixed number of goroutines"); [errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup). Depth: SKILL §1, §3.*

---

## 2. An unconfigured `errgroup` mistaken for bounded

**The problem:** reaching for `errgroup` and assuming it limits concurrency by default. A zero `Group`
"is valid, has no limit on the number of active goroutines, and does not cancel on error"
([errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup)) — without `SetLimit` it is exactly the
unbounded fan-out of §1, just with error collection.

```go
// WRONG — looks bounded, is not
var g errgroup.Group
for _, it := range items {
	it := it
	g.Go(func() error { return work(it) }) // every call spawns immediately
}

// RIGHT — set the limit ONCE, before any Go call
var g errgroup.Group
g.SetLimit(runtime.GOMAXPROCS(0)) // CPU-bound: near GOMAXPROCS
for _, it := range items {
	it := it
	g.Go(func() error { return work(it) })
}
```

*Source: [errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup) ("A negative value indicates no limit"; "The limit must not be modified while any goroutines in the group are active"). Depth: SKILL §3.*

---

## 3. Sizing a CPU-bound pool far above `GOMAXPROCS`

**The problem:** picking 100 (or 1000) workers for pure-compute work "to go faster." `GOMAXPROCS`
"sets the maximum number of CPUs that can be executing simultaneously"
([runtime.GOMAXPROCS](https://pkg.go.dev/runtime#GOMAXPROCS)); for CPU-bound work, goroutines past
that count cannot run in parallel — they queue for the same cores and add context-switch and cache
cost. More workers is not more throughput once the cores are full.

```go
// WRONG — 256 hashers on an 8-core box: 248 are just queued
g.SetLimit(256) // CPU-bound SHA-256 over a slice

// RIGHT — bound to the cores that can actually run it
g.SetLimit(runtime.GOMAXPROCS(0))
```

*Source: [runtime.GOMAXPROCS](https://pkg.go.dev/runtime#GOMAXPROCS). Sizing is workload-specific — measure (→ go-perf-methodology). Depth: SKILL §2.*

---

## 4. Sizing an I/O-bound pool at `GOMAXPROCS`

**The problem:** the inverse error — capping network/DB/RPC work at core count. An I/O-bound worker is
blocked (off-CPU) most of its life, so a few cores can host hundreds of in-flight requests; sizing at
`GOMAXPROCS` leaves the cores idle and the throughput on the table. The right ceiling is the
*downstream* limit (connection pool, rate limit), found by measuring where throughput plateaus.

```go
// WRONG — 8 workers for an HTTP fan-out on an 8-core box; cores sit idle on I/O wait
g.SetLimit(runtime.GOMAXPROCS(0))

// RIGHT — bound by the downstream resource, tuned by measurement
g.SetLimit(maxConns) // e.g. the HTTP client's MaxConnsPerHost, raised until throughput flattens
```

*Source: [Pipelines](https://go.dev/blog/pipelines) (fan-out "to parallelize CPU use and I/O"). "Higher" is a hypothesis to measure (→ go-perf-methodology). Depth: SKILL §2.*

---

## 5. One channel op per item on a hot path

**The problem:** sending items across a channel one at a time at high rate. Each send/recv takes the
channel's lock and copies the element ([go-perfbook](https://github.com/dgryski/go-perfbook);
`src/runtime/chan.go`); at high throughput this per-item overhead can rival the work itself. Batch a
slice per send to amortize it.

```go
// WRONG — one lock+copy (and a possible wake) per item
for _, it := range items {
	jobs <- it
}

// RIGHT — one send carries a batch; the worker ranges the slice
const batch = 256
for i := 0; i < len(items); i += batch {
	jobs <- items[i:min(i+batch, len(items))]
}
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook); `src/runtime/chan.go`. Whether a channel or a sharded mutex queue wins is workload-specific (→ go-perf-contention-and-sharding, measure via go-perf-methodology). Depth: SKILL §5.*

---

## 6. Unbuffered-channel handoff ping-pong in a throughput pipeline

**The problem:** an unbuffered channel between a producer and a worker forces a rendezvous on *every*
item — the sender blocks until the receiver is ready, serializing the two goroutines instead of
letting them overlap. For throughput, give the channel a buffer so producer and consumer run
concurrently.

```go
// WRONG — producer and consumer lock-step on each item
jobs := make(chan Job) // unbuffered: every send waits for a receive

// RIGHT — a buffer lets the two stages overlap and absorbs jitter
jobs := make(chan Job, 256)
```

*Source: unbuffered-vs-buffered semantics → go-channels-select. Depth: SKILL §5.*

---

## 7. Unbounded queue — losing backpressure

**The problem:** an unbounded queue (or unbounded fan-out) lets a fast producer race ahead of slow
consumers; the queue grows without limit and memory climbs until the process is OOM-killed — the same
"more memory than is available" failure as the unbounded goroutine case
([Pipelines](https://go.dev/blog/pipelines)). A *bounded* queue blocks the producer when full, coupling
its rate to the consumers'.

```go
// WRONG — grow a slice as the "queue"; no backpressure, unbounded memory
var queue []Job
for j := range incoming {
	queue = append(queue, j) // producer never waits; queue → ∞
}

// RIGHT — bounded channel IS the backpressure: send blocks when full
jobs := make(chan Job, 1024)
for j := range incoming {
	jobs <- j // blocks when full → producer slows to consumer rate
}
```

*Source: [Pipelines](https://go.dev/blog/pipelines). Depth: SKILL §6.*

---

## 8. `Acquire` without a deferred `Release`

**The problem:** acquiring a `semaphore.Weighted` and releasing it only on the happy path — a panic or
early `return` strands the weight, permanently shrinking the effective pool until it deadlocks. Pair
every `Acquire(ctx, n)` with `defer Release(n)`, and honor `ctx` on the blocking acquire.

```go
// WRONG — early return on error never releases; capacity leaks away
if err := sem.Acquire(ctx, w); err != nil {
	return err
}
if err := handle(j); err != nil {
	return err // sem.Release(w) never runs — weight lost forever
}
sem.Release(w)

// RIGHT — acquire, then defer release inside the worker
if err := sem.Acquire(ctx, w); err != nil {
	return err // Acquire failed; nothing to release ("leaves the semaphore unchanged")
}
go func() {
	defer sem.Release(w)
	handle(j)
}()
```

*Source: [semaphore](https://pkg.go.dev/golang.org/x/sync/semaphore) (Acquire "On failure, returns ctx.Err() and leaves the semaphore unchanged"; Release "releases the semaphore with a weight of n"). Depth: SKILL §4.*

---

## 9. Ignoring cancellation on the blocking acquire/send

**The problem:** a worker pool whose producer blocks on a full queue or a held semaphore with no way
out — when the caller's context is canceled (request aborted, deadline hit), the producer stays wedged
and the goroutines leak. Use the context-aware blockers: `semaphore.Acquire(ctx, n)` returns
`ctx.Err()` when "ctx is done" ([semaphore](https://pkg.go.dev/golang.org/x/sync/semaphore)), and
`errgroup.WithContext` cancels siblings "the first time a function passed to Go returns a non-nil
error" ([errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup)).

```go
// WRONG — no cancellation path; a full `jobs` wedges the producer past ctx cancel
for _, j := range jobs {
	queue <- j // blocks forever if consumers stopped and ctx is already done
}

// RIGHT — select on ctx so a canceled caller unblocks the producer
for _, j := range jobs {
	select {
	case queue <- j:
	case <-ctx.Done():
		return ctx.Err()
	}
}
```

*Source: [semaphore](https://pkg.go.dev/golang.org/x/sync/semaphore); [errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup). Context propagation depth → go-context. Depth: SKILL §6.*
