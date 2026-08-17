# Common `sync.Pool` Performance Mistakes
## Contents

- [1. Pooling a non-pointer value, so every Put allocates](#1-pooling-a-non-pointer-value-so-every-put-allocates)
- [2. Putting an over-grown buffer back, pinning its capacity](#2-putting-an-over-grown-buffer-back-pinning-its-capacity)
- [3. Not resetting a pooled item before reuse](#3-not-resetting-a-pooled-item-before-reuse)
- [4. Pooling something that owns a resource or needs cleanup](#4-pooling-something-that-owns-a-resource-or-needs-cleanup)
- [5. Assuming pooled items persist across GCs](#5-assuming-pooled-items-persist-across-gcs)
- [6. Adding a Pool on a low-churn path "to be safe"](#6-adding-a-pool-on-a-low-churn-path-to-be-safe)
- [7. Hand-padding the Pool against false sharing](#7-hand-padding-the-pool-against-false-sharing)
- [8. Claiming the pool helped without -benchmem / benchstat](#8-claiming-the-pool-helped-without--benchmem-benchstat)


`sync.Pool` anti-patterns in LLM-generated Go — the ways pooling fails to relieve GC pressure, or
actively makes memory worse. Each has a wrong/right contrast and a primary-source citation. The skill
(`go-perf-sync-pool`) owns the performance engineering; the *correctness contract* (items transient,
no-copy, the Reset data-safety rule) is owned by `go-sync-primitives`. RIGHT examples build clean under
`gofmt`, `go vet`, and `go test` on Go 1.25/1.26. Line citations are into a checkout of `golang/go` at
tip (`src/sync/pool.go`, `src/fmt/print.go`, `src/log/log.go`).

---

## 1. Pooling a non-pointer value, so every Put allocates

**The problem:** The model writes a `sync.Pool` of a slice or struct *value*. Because `Put(x any)`
boxes its argument into an interface, a non-pointer value forces a heap allocation to back the
interface word — re-introducing the very garbage the pool was meant to eliminate. Staticcheck flags it
as SA6002, "Storing non-pointer values in sync.Pool allocates memory"
([staticcheck SA6002](https://staticcheck.dev/docs/checks/#SA6002)). The standard library always pools
a pointer: `log` pools `*[]byte`, not `[]byte` ([log.go:168-172](https://go.dev/src/log/log.go)).

```go
// WRONG — pool holds []byte by value; each Put boxes the header into `any` → 1 alloc/op
var p = sync.Pool{New: func() any { return make([]byte, 0, 4096) }}

func put(b []byte) { p.Put(b[:0]) } // allocation hides here, defeating the pool

// RIGHT — pool a *[]byte; the pointer goes into the interface with no allocation
var p = sync.Pool{New: func() any { b := make([]byte, 0, 4096); return &b }}

func put(b *[]byte) { *b = (*b)[:0]; p.Put(b) }
```

*Source: [staticcheck SA6002](https://staticcheck.dev/docs/checks/#SA6002); `src/log/log.go`. Depth: SKILL §5.*

---

## 2. Putting an over-grown buffer back, pinning its capacity

**The problem:** One large request grows a pooled `*bytes.Buffer` to tens of MB; the model `Put`s it
back unconditionally, and that capacity is now pinned in the pool — across the per-P shards, a few
large requests can park giant buffers and *inflate* live heap. The Go team hit this in the standard
library and fixed it with a hard cap: "Proper usage of a sync.Pool requires each entry to have
approximately the same memory cost ... If the buffer is larger than the limit, we drop the buffer"
([fmt/print.go:156-164](https://go.dev/src/fmt/print.go), fixing [go.dev/issue/23199](https://go.dev/issue/23199)).

```go
// WRONG — a 50MB request's buffer is now retained in the pool forever
func put(buf *bytes.Buffer) { buf.Reset(); bufPool.Put(buf) }

// RIGHT — cap-check: drop oversized buffers so entries stay uniform in cost
func put(buf *bytes.Buffer) {
	if buf.Cap() > 64<<10 { // see go.dev/issue/23199
		return
	}
	buf.Reset()
	bufPool.Put(buf)
}
```

*Source: [go.dev/issue/23199](https://go.dev/issue/23199); `src/fmt/print.go`, `src/log/log.go`. Depth: SKILL §6.*

---

## 3. Not resetting a pooled item before reuse

**The problem:** `Get` returns reused memory in whatever state the last user left it —
"Callers should not assume any relation between values passed to Pool.Put and the values returned by
Get" ([pool.go:124-128](https://go.dev/src/sync/pool.go)). The model uses the item directly and leaks
the previous request's bytes into the next. The fix is to `Reset` on `Get` (safest) or guarantee a
reset on every `Put`.

```go
// WRONG — buf may still hold the previous caller's data
func render(d []byte) string {
	buf := bufPool.Get().(*bytes.Buffer)
	defer bufPool.Put(buf)
	buf.Write(d) // appends to stale contents
	return buf.String()
}

// RIGHT — start clean
func render(d []byte) string {
	buf := bufPool.Get().(*bytes.Buffer)
	buf.Reset()
	defer bufPool.Put(buf)
	buf.Write(d)
	return buf.String()
}
```

*Source: `src/sync/pool.go:124-128`. Depth: SKILL §4 (data-safety contract → `go-sync-primitives`).*

---

## 4. Pooling something that owns a resource or needs cleanup

**The problem:** The model pools connections, files, or anything with a `Close()`, expecting the pool
to be a lifecycle manager. But "Any item stored in the Pool may be removed automatically at any time
without notification" ([pool.go:18-20](https://go.dev/src/sync/pool.go)) — the runtime drops items
silently, so the cleanup never runs and the resource leaks. A Pool is a cache of fungible scratch, not
a resource pool.

```go
// WRONG — sync.Pool as a connection pool; dropped items never get Close()d → fd leak
var conns = sync.Pool{New: func() any { c, _ := net.Dial("tcp", addr); return c }}

// RIGHT — use a purpose-built pool with explicit lifecycle (database/sql, or a bounded chan)
// sync.Pool is only for fungible, disposable scratch like *bytes.Buffer / *[]byte.
var bufPool = sync.Pool{New: func() any { return new(bytes.Buffer) }}
```

*Source: `src/sync/pool.go:18-20, 39-42`. Depth: SKILL §1.*

---

## 5. Assuming pooled items persist across GCs

**The problem:** The model treats the Pool as durable storage — "I Put it, so it's there." Each GC the
runtime promotes the primary cache to the victim cache and drops the previous victim, so an unused item
survives **exactly one GC** and is gone after two ([pool.go:265-281](https://go.dev/src/sync/pool.go)).
Relying on a `Get` finding a specific earlier `Put` is a bug.

```go
// WRONG — stash a precomputed value and expect to read it back later
pool.Put(expensiveResult) // may be gone at the next-but-one GC
// ... later ...
r := pool.Get().(*Result) // could be a brand-new New() value, not expensiveResult

// RIGHT — Pool is a free list of interchangeable scratch, not a key-value cache.
// For memoized results use a map+Mutex or an LRU; for one-time init use sync.Once.
```

*Source: Go 1.13 victim cache ([release notes](https://go.dev/doc/go1.13#sync)); `src/sync/pool.go:258-281`. Depth: SKILL §3.*

---

## 6. Adding a Pool on a low-churn path "to be safe"

**The problem:** The model sprinkles a `sync.Pool` on a path that allocates rarely or runs on one
goroutine, assuming pooling is always a win. The per-P plumbing (procPin, the shared chain,
work-stealing) and the retained memory can make it *slower* and *heavier* than a plain allocation:
"a free list maintained as part of a short-lived object is not a suitable use for a Pool, since the
overhead does not amortize well" ([pool.go:39-42](https://go.dev/src/sync/pool.go)).

```go
// WRONG — pool on a cold path; overhead > the allocation it saves, and it retains memory
func parseOnce(p []byte) *Doc {
	d := docPool.Get().(*Doc) // runs once per process; pooling buys nothing
	...
}

// RIGHT — profile first; pool only the scratch the alloc profile proves dominant under load.
// Cold path: just allocate.
func parseOnce(p []byte) *Doc { return new(Doc) }
```

*Source: `src/sync/pool.go:39-42`. Depth: SKILL §7; the "should I" gate → `go-perf-methodology`.*

---

## 7. Hand-padding the Pool against false sharing

**The problem:** Knowing false sharing exists, the model wraps the Pool or its items in manual
cache-line padding. It is wasted effort: the runtime already pads each per-P `poolLocal` —
`pad [128 - unsafe.Sizeof(poolLocalInternal{})%128]byte`, "Prevents false sharing"
([pool.go:73-78](https://go.dev/src/sync/pool.go)). The sharding and padding that make a Pool scale are
internal; you do not re-implement them.

```go
// WRONG — wrapping pooled items in padding to "avoid false sharing on the pool"
type padded struct {
	buf bytes.Buffer
	_   [64]byte
} // pointless; the pool already shards per-P

// RIGHT — pool the item directly; trust the runtime's per-P padded poolLocal
var bufPool = sync.Pool{New: func() any { return new(bytes.Buffer) }}
```

*Source: `src/sync/pool.go:73-78`. Depth: SKILL §2; general padding → `go-perf-false-sharing`.*

---

## 8. Claiming the pool helped without `-benchmem` / benchstat

**The problem:** The model adds a Pool and asserts "fewer allocations now" with no measurement. The
whole point is `allocs/op`, which `-benchmem` reports deterministically — and a value-typed `Put`
(mistake 1) can leave it stubbornly nonzero. Without an A/B you cannot tell a real win from a wash, and
`~` from benchstat means the complexity bought nothing.

```sh
# WRONG — "I added a sync.Pool, allocations are down" (no evidence)

# RIGHT — measure allocs/op and compare pool vs no-pool on the same machine
go test -run='^$' -bench=Render -benchmem -count=10 > nopool.txt
# (add the pool)
go test -run='^$' -bench=Render -benchmem -count=10 > pool.txt
benchstat nopool.txt pool.txt   # want a real allocs/op drop, p<0.05 — not ~
```

*Source: measurement discipline → `go-perf-benchmarking-statistics`, `go-perf-methodology`. Depth: SKILL §5, §7.*
