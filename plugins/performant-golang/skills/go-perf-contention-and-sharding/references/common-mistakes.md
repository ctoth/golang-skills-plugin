# Common Contention & Sharding Mistakes
## Contents

- [1. One global mutex over a hot map under write-heavy load](#1-one-global-mutex-over-a-hot-map-under-write-heavy-load)
- [2. Assuming sync.Map is the fast general concurrent map](#2-assuming-syncmap-is-the-fast-general-concurrent-map)
- [3. Sharding on a weak hash, recreating one hot shard](#3-sharding-on-a-weak-hash-recreating-one-hot-shard)
- [4. Unpadded shards that false-share a cache line](#4-unpadded-shards-that-false-share-a-cache-line)
- [5. One global atomic counter hammered by every core](#5-one-global-atomic-counter-hammered-by-every-core)
- [6. Acquiring the lock once per item instead of per batch](#6-acquiring-the-lock-once-per-item-instead-of-per-batch)
- [7. Letting a stampede duplicate the same expensive call](#7-letting-a-stampede-duplicate-the-same-expensive-call)
- [8. Sharding without measuring whether the lock was the bottleneck](#8-sharding-without-measuring-whether-the-lock-was-the-bottleneck)


Lock-contention anti-patterns in LLM-generated Go — the failures that cap throughput on a shared data
structure: one hot lock left unsharded, `sync.Map` reached for by reflex, a weak hash that recreates a
single hot shard, a global atomic hammered by every core. Each has a wrong/right contrast and a
primary-source citation. The skill (`go-perf-contention-and-sharding`) owns the perf depth; this file
holds the recurring failures. RIGHT examples build clean under `gofmt`, `go vet`, and `go test` on Go
1.26. The *correctness* of the primitives (`sync.Map`'s two cases, the no-copy Mutex rule) lives in
`go-sync-primitives`; cache-line padding lives in `go-perf-false-sharing`; measuring the contention
lives in `go-perf-block-mutex-profiles`.

---

## 1. One global mutex over a hot map under write-heavy load

**The problem:** A map shared by many goroutines is wrapped in a single `Mutex`. Under concurrent
writes every goroutine serializes through that one lock, so throughput flatlines (or drops) as cores
are added. Sharding the lock — N shards each guarding a slice of the keyspace, keys hashed to a shard —
lets operations on different keys proceed in parallel and "may significantly reduce lock contention"
([sync](https://pkg.go.dev/sync#Map)); `orcaman/concurrent-map` exists precisely to shard "the map with
minimal time spent waiting for locks" ([orcaman/concurrent-map](https://github.com/orcaman/concurrent-map)).

```go
// WRONG — every Store on any key contends the one lock
type Cache struct {
	mu sync.Mutex
	m  map[string]int
}
func (c *Cache) Store(k string, v int) { c.mu.Lock(); c.m[k] = v; c.mu.Unlock() }

// RIGHT — N lock-striped shards; keys in different shards never contend (SKILL §2)
func (s *ShardedMap) Store(k string, v int) {
	sh := s.shard(k) // &s.shards[fnv32(k)%shardCount]
	sh.mu.Lock()
	sh.m[k] = v
	sh.mu.Unlock()
}
```

*Source: [sync#Map](https://pkg.go.dev/sync#Map), [orcaman/concurrent-map](https://github.com/orcaman/concurrent-map). Depth: SKILL §2.*

---

## 2. Assuming `sync.Map` is the fast general concurrent map

**The problem:** The model swaps a contended `map`+`Mutex` for `sync.Map` expecting a speedup on a
general read-write workload. But `sync.Map` is "specialized" and "Most code should use a plain Go map
instead, with separate locking" — it is optimized only for "(1) when the entry for a given key is only
ever written once but read many times ... or (2) when multiple goroutines read, write, and overwrite
entries for disjoint sets of keys" ([sync](https://pkg.go.dev/sync#Map)). For overlapping-key
read-write churn a sharded plain map is usually faster *and* type-safe.

```go
// WRONG — sync.Map for general read-write churn: any values, type assertion per read, slower here
var m sync.Map
m.Store("k", 1)
v, _ := m.Load("k") // v is any

// RIGHT — sharded typed map for the general case; sync.Map only for its two documented cases
v, ok := shardedMap.Load("k") // v is int, no assertion, contention split across shards
```

*Source: [sync#Map](https://pkg.go.dev/sync#Map). Depth: SKILL §4. Correctness: `go-sync-primitives`.*

---

## 3. Sharding on a weak hash, recreating one hot shard

**The problem:** Keys are mapped to shards by `len(key)`, the first byte, or the low bits of a
sequential id. These cluster — most keys land on one shard, which becomes as contended as the original
single lock, and the other shards sit idle. The shard selector must be a real hash that spreads keys;
`orcaman/concurrent-map` uses FNV-1a ([orcaman/concurrent-map](https://github.com/orcaman/concurrent-map)).

```go
// WRONG — clusters keys: every key of the same length shares one shard
func (s *ShardedMap) shard(k string) *shard { return &s.shards[len(k)%shardCount] }

// RIGHT — FNV-1a spreads keys evenly across shards
func (s *ShardedMap) shard(k string) *shard { return &s.shards[fnv32(k)%shardCount] }
```

*Source: [orcaman/concurrent-map](https://github.com/orcaman/concurrent-map). Depth: SKILL §2.*

---

## 4. Unpadded shards that false-share a cache line

**The problem:** Shards are packed adjacently in an array, so two shards' locks land on the same
64-byte cache line. A core writing shard 0's lock invalidates the line holding shard 1's lock, so
independent locks still bounce the line between cores — false sharing — and the sharded version barely
outscales the single lock. Pad each shard (or counter cell) to a cache line.

```go
// WRONG — shards packed tight; neighbours share a cache line and bounce it
type shard struct {
	mu sync.RWMutex
	m  map[string]int
}

// RIGHT — pad so each shard occupies its own cache line (mechanics: go-perf-false-sharing)
type shard struct {
	mu sync.RWMutex
	m  map[string]int
	_  [64 - (unsafe.Sizeof(sync.RWMutex{})+unsafe.Sizeof(map[string]int(nil)))%64]byte
}
```

*Source: SKILL §2–3. Depth/padding: `go-perf-false-sharing`.*

---

## 5. One global atomic counter hammered by every core

**The problem:** A single `atomic.Int64` is incremented by every goroutine. Each `Add` must acquire
exclusive ownership of that one cache line, so under load the line ping-pongs between cores and the
"lock-free" counter contends as badly as a mutex. Stripe the counter into per-core cells and sum on
read.

```go
// WRONG — one cache line, every core fighting for it
var total atomic.Int64
func record() { total.Add(1) }

// RIGHT — striped cells, each on its own cache line; Sum aggregates (SKILL §5)
func (c *StripedCounter) Add(id uint64, d int64) { c.cells[id%shardCount].n.Add(d) }
func (c *StripedCounter) Sum() (t int64) {
	for i := range c.cells {
		t += c.cells[i].n.Load()
	}
	return
}
```

*Source: SKILL §5. Cost model: `go-perf-atomics-vs-locks`. Padding: `go-perf-false-sharing`.*

---

## 6. Acquiring the lock once per item instead of per batch

**The problem:** A loop locks, mutates one item, and unlocks on every iteration, paying the
acquisition cost N times and maximizing the window for other goroutines to pile up on the lock. When
the whole batch can be applied under one acquisition, do so.

```go
// WRONG — N lock/unlock round-trips
for _, item := range items {
	mu.Lock()
	queue = append(queue, item)
	mu.Unlock()
}

// RIGHT — one acquisition amortized over the batch
mu.Lock()
queue = append(queue, items...)
mu.Unlock()
```

*Source: SKILL §6. Small-critical-section rule: `go-sync-primitives`.*

---

## 7. Letting a stampede duplicate the same expensive call

**The problem:** On a cache miss, every concurrent requester for the same key independently runs the
expensive load (a DB query, an RPC) — a thundering herd that multiplies the work and the load on the
backend. `singleflight.Group.Do` makes "only one execution ... in-flight for a given key at a time" and
hands the same result to the duplicate callers ([singleflight](https://pkg.go.dev/golang.org/x/sync/singleflight)).

```go
// WRONG — 1000 concurrent misses for "k" run 1000 identical DB loads
func (c *Cache) Fetch(ctx context.Context, k string) (*Row, error) { return loadFromDB(ctx, k) }

// RIGHT — singleflight collapses them to one load; the rest wait and share the result
func (c *Cache) Fetch(ctx context.Context, k string) (*Row, error) {
	v, err, _ := c.g.Do(k, func() (any, error) { return loadFromDB(ctx, k) })
	if err != nil {
		return nil, err
	}
	return v.(*Row), nil
}
```

*Source: [singleflight](https://pkg.go.dev/golang.org/x/sync/singleflight). Depth: SKILL §7.*

---

## 8. Sharding without measuring whether the lock was the bottleneck

**The problem:** The model shards a map on a hunch, adding complexity, when the contention was never
the bottleneck — or the mutex profile was empty because it was never enabled. Block and mutex profiling
record nothing until turned on: `SetMutexProfileFraction` "controls the fraction of mutex contention
events ... To turn off profiling entirely, pass rate 0" ([runtime](https://pkg.go.dev/runtime#SetMutexProfileFraction)),
and `SetBlockProfileRate` likewise ([runtime](https://pkg.go.dev/runtime#SetBlockProfileRate)). Prove
the wait first, then shard, then benchstat the result.

```go
// WRONG — shard first, hope it helped, ship it
//   (no mutex profile; maybe the lock was never hot, maybe the gain is noise)

// RIGHT — enable the profile, confirm the contention, then measure the fix
runtime.SetMutexProfileFraction(5) // 0 = off (the default); now /debug/pprof/mutex has data
// go tool pprof http://host/debug/pprof/mutex  → confirm one lock dominates the wait
// then: benchstat old.txt new.txt over b.RunParallel, n≥10
```

*Source: [runtime#SetMutexProfileFraction](https://pkg.go.dev/runtime#SetMutexProfileFraction). Depth: `go-perf-block-mutex-profiles`, `go-perf-benchmarking-statistics`.*
