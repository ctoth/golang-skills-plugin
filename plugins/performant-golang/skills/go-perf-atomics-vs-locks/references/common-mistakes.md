# Common Atomics-vs-Locks Performance Mistakes
## Contents

- [1. A Mutex to guard a single counter](#1-a-mutex-to-guard-a-single-counter)
- [2. Reaching for RWMutex to "make reads faster" on a short critical section](#2-reaching-for-rwmutex-to-make-reads-faster-on-a-short-critical-section)
- [3. Assuming RWMutex scales up with more reader cores](#3-assuming-rwmutex-scales-up-with-more-reader-cores)
- [4. A single global atomic counter that won't scale](#4-a-single-global-atomic-counter-that-wont-scale)
- [5. Locking a read-mostly config on every read](#5-locking-a-read-mostly-config-on-every-read)
- [6. Hand-rolling a lock-free structure for an unmeasured bottleneck](#6-hand-rolling-a-lock-free-structure-for-an-unmeasured-bottleneck)
- [7. Using the legacy free functions instead of typed atomics](#7-using-the-legacy-free-functions-instead-of-typed-atomics)


Performance anti-patterns in LLM-generated Go synchronization — the failures that pick the wrong
primitive for the *cost* profile (not the correctness) of the work. Each has a wrong/right contrast
and a primary-source citation. The skill (`go-perf-atomics-vs-locks`) owns the cost tradeoff; this
file holds the depth on the recurring failures. RIGHT examples build clean under `gofmt`, `go vet`,
and `go test` on Go 1.26. The no-copy/`copylocks` rule, "prefer typed atomics," and the "one word"
boundary are *correctness*, owned by `go-sync-primitives`; memory ordering is `go-race-and-memory-model`.

---

## 1. A Mutex to guard a single counter

**The problem:** The model wraps a one-word counter in a `sync.Mutex`, paying the lock's full
bookkeeping for work an atomic does in one instruction. An uncontended mutex *is* a CAS already —
its fast path is "`// Fast path: grab unlocked mutex.`" `atomic.CompareAndSwapInt32(&m.state, 0,
mutexLocked)` (`src/internal/sync/mutex.go`) — so a typed atomic does the same single instruction and
skips the slow path entirely.

```go
// WRONG — a Mutex around one int64; nothing here needs mutual exclusion across fields
type Stats struct {
	mu sync.Mutex
	n  int64
}
func (s *Stats) Inc() { s.mu.Lock(); s.n++; s.mu.Unlock() }

// RIGHT — one word, so one atomic instruction (typed atomic, Go 1.19+)
type Stats struct{ n atomic.Int64 }
func (s *Stats) Inc()         { s.n.Add(1) }
func (s *Stats) Value() int64 { return s.n.Load() }
```

*Source: `src/internal/sync/mutex.go` (fast-path CAS); [sync/atomic](https://pkg.go.dev/sync/atomic). Depth: SKILL §1–2.*

---

## 2. Reaching for `RWMutex` to "make reads faster" on a short critical section

**The problem:** The data is read-heavy, so the model swaps `Mutex` for `RWMutex` by reflex. For a
short critical section (a map lookup, a field read) this is *slower*: `RLock` does its own atomic add
on a shared counter (`rw.readerCount.Add(1)`, `src/sync/rwmutex.go`) and the struct is heavier than a
`Mutex`. The per-`RLock` overhead dominates the tiny section.

```go
// WRONG — RWMutex for a one-line read section; the RLock bookkeeping costs more than the read
type Cache struct {
	mu sync.RWMutex
	m  map[string]int
}
func (c *Cache) Get(k string) int { c.mu.RLock(); defer c.mu.RUnlock(); return c.m[k] }

// RIGHT — a plain Mutex is faster when the critical section is short
type Cache struct {
	mu sync.Mutex
	m  map[string]int
}
func (c *Cache) Get(k string) int { c.mu.Lock(); defer c.mu.Unlock(); return c.m[k] }
```

`RWMutex` pays off only when reads vastly dominate AND each read section is long — measured, not assumed.

*Source: `src/sync/rwmutex.go` (RLock atomic add, heavier struct); [sync#RWMutex](https://pkg.go.dev/sync#RWMutex). Depth: SKILL §4.*

---

## 3. Assuming `RWMutex` scales up with more reader cores

**The problem:** The model expects an `RWMutex` to get faster as more cores read concurrently. The
opposite happens for short sections: every reader does an atomic `Add` on the *same* `readerCount`
word, so they contend on one cache line. The Go issue is explicit: `R{Lock,Unlock}` "degrades by a
factor of 8x as it saturates threads and cores, presumably due to cache contention on
`&rw.readerCount`" ([golang/go#17973](https://github.com/golang/go/issues/17973)).

```text
# WRONG — "more readers → RWMutex wins, so RWMutex everywhere"
#   measured: ~72 ns/op single-threaded → ~602 ns/op at 64 cores (8x WORSE)

# RIGHT — for read-mostly state, avoid the shared reader counter entirely:
#   - plain Mutex if sections are short
#   - atomic.Pointer copy-on-write if the value can be published immutably (SKILL §5)
#   - shard the state if writes are frequent (go-perf-contention-and-sharding)
```

*Source: [golang/go#17973](https://github.com/golang/go/issues/17973). Depth: SKILL §4.*

---

## 4. A single global atomic counter that won't scale

**The problem:** The model replaces a global mutex-guarded counter with a global `atomic.Int64` and
expects it to scale. It doesn't: a `LOCK`-prefixed instruction needs the cache line exclusively, so
one hot word hammered by every core ping-pongs the line and throughput collapses — the same coherency
tax a contended lock pays, minus the parking.

```go
// WRONG — one global atomic every core increments; the single cache line bounces across all cores
var hits atomic.Int64
func record() { hits.Add(1) }

// RIGHT — shard across cache-line-padded cells; sum on read (sketch)
type counter struct {
	v atomic.Int64
	_ [56]byte // pad to a 64-byte cache line so neighbors don't false-share
}
var shards [64]counter
func record(g int) { shards[g&63].v.Add(1) }
```

The padding to a cache line is *false sharing* (`go-perf-false-sharing`); the sharding is
`go-perf-contention-and-sharding`. The point: an atomic removes the *lock* cost, not the *coherency* cost.

*Source: SKILL §3; [golang/go#17973](https://github.com/golang/go/issues/17973) (same cache-contention mechanism). Routes: `go-perf-false-sharing`, `go-perf-contention-and-sharding`.*

---

## 5. Locking a read-mostly config on every read

**The problem:** A rarely-changing config is read on every request under a `Mutex` (or `RWMutex`), so
every request pays lock bookkeeping for data that almost never changes. For read-mostly state that can
be published immutably, an `atomic.Pointer[T]` copy-on-write swap makes reads a single atomic load
with no lock at all.

```go
// WRONG — every read takes a lock for data that changes once an hour
type Server struct {
	mu  sync.RWMutex
	cfg *Config
}
func (s *Server) timeout() time.Duration { s.mu.RLock(); defer s.mu.RUnlock(); return s.cfg.Timeout }

// RIGHT — copy-on-write: readers do one atomic load; the rare writer swaps a fresh pointer
type Server struct{ cfg atomic.Pointer[Config] }
func (s *Server) timeout() time.Duration { return s.cfg.Load().Timeout }
func (s *Server) reload(c *Config)       { s.cfg.Store(c) } // never mutate *Config after Store
```

The invariant: once stored, the `*Config` is immutable — the writer always allocates a new one. The
publish/load happens-before is `go-race-and-memory-model`.

*Source: [sync/atomic](https://pkg.go.dev/sync/atomic) (`atomic.Pointer`). Depth: SKILL §5.*

---

## 6. Hand-rolling a lock-free structure for an unmeasured bottleneck

**The problem:** The model writes a CAS-loop "lock-free" queue or counter to avoid a lock that was
never proven to be hot. A correct `Mutex` is cheap uncontended (§1), and a subtly-wrong lock-free
algorithm adds bugs that `-race` cannot always catch. The package itself steers away: atomics
"require great care to be used correctly. Except for special, low-level applications, synchronization
is better done with channels or the facilities of the sync package" ([sync/atomic](https://pkg.go.dev/sync/atomic)).

```text
# WRONG — "I'll make it lock-free for speed" with no mutex profile
#   a hand-rolled CAS loop spanning two fields → ABA / lost-update bugs, no measured win

# RIGHT — earn it with a measurement first
go tool pprof http://host/debug/pprof/mutex   # enable SetMutexProfileFraction first
#   is this lock actually a top contention source? if not, a plain Mutex is the right answer
```

Order of escalation: plain `Mutex` → typed atomic for one word → `atomic.Pointer` copy-on-write →
(only with a profile) something more exotic. The "should I" gate is `go-perf-methodology`.

*Source: [sync/atomic](https://pkg.go.dev/sync/atomic) ("great care"). Depth: SKILL §6. Routes: `go-perf-block-mutex-profiles`, `go-perf-methodology`.*

---

## 7. Using the legacy free functions instead of typed atomics

**The problem:** The model writes `atomic.AddInt64(&s.n, 1)` against a bare `int64` field. The free
functions still work, but the docs route you to the typed methods: "Consider using the more ergonomic
and less error-prone `Int64.Add` instead (particularly if you target 32-bit platforms...)"
([sync/atomic](https://pkg.go.dev/sync/atomic)). On 32-bit platforms a bare `int64` can even be
misaligned and panic — the typed `atomic.Int64` guarantees alignment.

```go
// WRONG — legacy free function on a bare field; alignment is the caller's problem on 32-bit
type Stats struct{ n int64 }
func (s *Stats) Inc() { atomic.AddInt64(&s.n, 1) }

// RIGHT — typed atomic; whole API is methods, alignment guaranteed
type Stats struct{ n atomic.Int64 }
func (s *Stats) Inc() { s.n.Add(1) }
```

The "prefer typed atomics" rule is correctness, owned by `go-sync-primitives`; the perf note here is
that the typed value *is* the single-instruction path with no alignment footgun.

*Source: [sync/atomic](https://pkg.go.dev/sync/atomic) (Int64.Add recommendation, alignment). Routes: `go-sync-primitives`.*
