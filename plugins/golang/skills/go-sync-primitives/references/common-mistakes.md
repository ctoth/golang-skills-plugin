# Common Go Sync-Primitive Mistakes
## Contents

- [1. Copying a struct that contains a Mutex (value receiver / by-value param)](#1-copying-a-struct-that-contains-a-mutex-value-receiver-by-value-param)
- [2. Returning a struct-with-Mutex by value](#2-returning-a-struct-with-mutex-by-value)
- [3. Lock() without defer Unlock() — losing the lock on an early return](#3-lock-without-defer-unlock-losing-the-lock-on-an-early-return)
- [4. Embedding a Mutex in a struct — leaking Lock/Unlock into the API](#4-embedding-a-mutex-in-a-struct-leaking-lockunlock-into-the-api)
- [5. RWMutex used for a write-heavy (or trivial) critical section](#5-rwmutex-used-for-a-write-heavy-or-trivial-critical-section)
- [6. Mixing atomic and non-atomic access to the same word](#6-mixing-atomic-and-non-atomic-access-to-the-same-word)
- [7. Using an atomic where the invariant spans more than one word](#7-using-an-atomic-where-the-invariant-spans-more-than-one-word)
- [8. sync.Map reached for as a general concurrent map](#8-syncmap-reached-for-as-a-general-concurrent-map)
- [9. sync.Pool item used without reset, or assumed to persist](#9-syncpool-item-used-without-reset-or-assumed-to-persist)
- [10. sync.Once misused for per-key initialization](#10-synconce-misused-for-per-key-initialization)


Anti-patterns in LLM-generated Go synchronization code, each with wrong/right code and a primary-source
citation. The policy root (`go-idiomatic-discipline`) bans fighting the language; this file holds the
shared-memory-synchronization depth. RIGHT examples are taken from a module that builds clean under
`gofmt`, `go vet`, and `go test -race` on Go 1.26.

---

## 1. Copying a struct that contains a Mutex (value receiver / by-value param)

**The problem:** The model writes a method with a value receiver, or passes a struct-with-`Mutex` by
value. Copying duplicates the lock state, so callers lock *different* copies and the mutual exclusion
silently disappears. "A Mutex must not be copied after first use" ([sync](https://pkg.go.dev/sync#Mutex));
"synchronization objects such as `sync.Mutex` must not be copied" ([Google](https://google.github.io/styleguide/go/decisions#copying)).
`go vet`'s `copylocks` analyzer reports it: "check for locks erroneously passed by value" ([cmd/vet](https://pkg.go.dev/cmd/vet)).

```go
// WRONG — value receiver copies the Mutex; go vet: "Inc passes lock by value: ...Counter contains sync.Mutex"
type Counter struct {
	mu sync.Mutex
	n  int
}
func (c Counter) Inc() { c.mu.Lock(); c.n++; c.mu.Unlock() } // operates on a COPY

// RIGHT — pointer receiver; the one real lock guards the one real field
func (c *Counter) Inc() {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.n++
}
```

*Source: [sync — Mutex](https://pkg.go.dev/sync#Mutex); [Google — Copying](https://google.github.io/styleguide/go/decisions#copying); [cmd/vet](https://pkg.go.dev/cmd/vet). Depth: SKILL §2.*

---

## 2. Returning a struct-with-Mutex by value

**The problem:** A "snapshot" or accessor returns the whole guarded struct by value while the lock is
held. The return copies the in-use `Mutex` — `copylocks` flags `"return copies lock value"` — and hands
the caller a detached copy whose lock guards nothing.

```go
// WRONG — returning *g copies the live Mutex; go vet: "return copies lock value"
func Snapshot(g *Guarded) Guarded {
	g.mu.Lock()
	defer g.mu.Unlock()
	return *g
}

// RIGHT — return only the protected data, copied under the lock
func Snapshot(g *Guarded) int {
	g.mu.Lock()
	defer g.mu.Unlock()
	return g.n
}
```

*Source: [sync — Mutex](https://pkg.go.dev/sync#Mutex); [cmd/vet](https://pkg.go.dev/cmd/vet). Depth: SKILL §2.*

---

## 3. `Lock()` without `defer Unlock()` — losing the lock on an early return

**The problem:** The model locks, then `return`s on an error or miss before the bare `Unlock`. The
function exits still holding the lock; the next `Lock` deadlocks the whole program — no panic, no log.
Putting `defer mu.Unlock()` on the line right after `mu.Lock()` makes every return path release it.

```go
// WRONG — the !ok return skips Unlock; the lock is held forever
func (c *Cache) Get(k string) (V, error) {
	c.mu.Lock()
	v, ok := c.m[k]
	if !ok {
		return V{}, errNotFound // exits while still locked → next Lock deadlocks
	}
	c.mu.Unlock()
	return v, nil
}

// RIGHT — defer Unlock immediately after Lock
func (c *Cache) Get(k string) (V, error) {
	c.mu.Lock()
	defer c.mu.Unlock()
	v, ok := c.m[k]
	if !ok {
		return V{}, errNotFound
	}
	return v, nil
}
```

*Source: [Google — receiver type (the Lock/defer Unlock shape)](https://google.github.io/styleguide/go/decisions#receiver_type). Depth: SKILL §3.*

---

## 4. Embedding a Mutex in a struct — leaking Lock/Unlock into the API

**The problem:** Writing `sync.Mutex` with no field name embeds it, promoting `Lock`/`Unlock` onto the
outer type. On an exported type those become public API any caller can use to deadlock you: "The `Mutex`
field, and the `Lock` and `Unlock` methods are unintentionally part of the exported API" ([Uber](https://github.com/uber-go/guide/blob/master/style.md#zero-value-mutexes-are-valid)).
"Do not embed the mutex on the struct, even if the struct is not exported."

```go
// WRONG — embedded; SMap.Lock() / SMap.Unlock() are now exported API
type SMap struct {
	sync.Mutex
	data map[string]string
}

// RIGHT — named, unexported field; the lock is an implementation detail
type SMap struct {
	mu   sync.Mutex
	data map[string]string
}
```

*Source: [Uber — Zero-value Mutexes are Valid](https://github.com/uber-go/guide/blob/master/style.md#zero-value-mutexes-are-valid). Depth: SKILL §4.*

---

## 5. `RWMutex` used for a write-heavy (or trivial) critical section

**The problem:** The model reaches for `sync.RWMutex` "for performance" on data that is written as often
as it is read, or whose critical sections are a single field access. The reader-count bookkeeping makes
`RWMutex` *slower* than a plain `Mutex` unless reads vastly dominate. Default to `Mutex`; switch only on
a measured read-heavy profile.

```go
// WRONG — RWMutex on a counter that is mostly written; RLock buys nothing and costs more
type Counter struct {
	mu sync.RWMutex
	n  int
}
func (c *Counter) Inc() { c.mu.Lock(); c.n++; c.mu.Unlock() } // writes dominate

// RIGHT — a plain Mutex (or an atomic for one word, see #6)
type Counter struct {
	mu sync.Mutex
	n  int
}
func (c *Counter) Inc() { c.mu.Lock(); c.n++; c.mu.Unlock() }
```

*Source: [sync — RWMutex](https://pkg.go.dev/sync#RWMutex). Depth: SKILL §5.*

---

## 6. Mixing atomic and non-atomic access to the same word

**The problem:** One goroutine updates a counter with `atomic.AddInt64`, another reads it with a plain
`s.n`. The plain read is unsynchronized — a data race the atomic write does not fix. Every access to an
atomically-managed word must go through the atomic methods. The typed atomics (1.19+) make this hard to
get wrong because the value has *no* plain-access path: "Consider using the more ergonomic and less
error-prone Int64.Add instead" ([sync/atomic](https://pkg.go.dev/sync/atomic)).

```go
// WRONG — atomic write, plain read: the read still races (caught by go test -race)
type Stats struct{ n int64 }
func (s *Stats) Inc()         { atomic.AddInt64(&s.n, 1) }
func (s *Stats) Value() int64 { return s.n } // unsynchronized read → race

// RIGHT — typed atomic; every access is a method, so no plain path exists
type Stats struct{ n atomic.Int64 }
func (s *Stats) Inc()         { s.n.Add(1) }
func (s *Stats) Value() int64 { return s.n.Load() }
```

*Source: [sync/atomic](https://pkg.go.dev/sync/atomic). Depth: SKILL §7; the race definition in `go-race-and-memory-model`.*

---

## 7. Using an atomic where the invariant spans more than one word

**The problem:** The model makes two related fields atomic and assumes the pair stays consistent. A
single atomic protects exactly one word; two atomics can be observed mid-update, between the two writes.
A multi-field invariant needs a `Mutex`. Atomics are low-level: "Except for special, low-level
applications, synchronization is better done with channels or the facilities of the sync package"
([sync/atomic](https://pkg.go.dev/sync/atomic)).

```go
// WRONG — two atomics can't keep a two-field invariant; a reader can see new len with old data ptr
type Buf struct {
	ptr atomic.Pointer[[]byte]
	len atomic.Int64 // updated separately from ptr → torn view
}

// RIGHT — a Mutex makes the multi-field update atomic as a unit
type Buf struct {
	mu   sync.Mutex
	data []byte // len(data) and the backing array move together under mu
}
func (b *Buf) Set(d []byte) { b.mu.Lock(); b.data = d; b.mu.Unlock() }
```

*Source: [sync/atomic](https://pkg.go.dev/sync/atomic). Depth: SKILL §7.*

---

## 8. `sync.Map` reached for as a general concurrent map

**The problem:** The model uses `sync.Map` for any shared map. Outside its two documented cases it is
slower and untyped (`any` keys and values). "The Map type is optimized for two common use cases: (1)
when the entry for a given key is only ever written once but read many times ... or (2) when multiple
goroutines read, write, and overwrite entries for disjoint sets of keys" ([sync](https://pkg.go.dev/sync#Map)).
For everything else, a typed `map` plus a `Mutex` is faster and clearer.

```go
// WRONG — sync.Map for a general read-write map: untyped, slower for churn
var m sync.Map
m.Store("k", 1)
v, _ := m.Load("k") // v is any; every read needs a type assertion

// RIGHT — typed map guarded by a Mutex
type Cache struct {
	mu sync.Mutex
	m  map[string]int
}
func (c *Cache) Get(k string) (int, bool) {
	c.mu.Lock()
	defer c.mu.Unlock()
	v, ok := c.m[k]
	return v, ok
}
```

*Source: [sync — Map](https://pkg.go.dev/sync#Map). Depth: SKILL §8.*

---

## 9. `sync.Pool` item used without reset, or assumed to persist

**The problem:** Two failures, same primitive. (a) The model `Get`s a pooled buffer and uses it without
`Reset`, leaking the previous user's bytes into the next caller. (b) The model treats the Pool as
storage, assuming an item put in will still be there later — but "Any item stored in the Pool may be
removed automatically at any time without notification" ([sync](https://pkg.go.dev/sync#Pool)). A Pool is
a cache for transient, reconstructable items, never storage and never for things needing cleanup.

```go
// WRONG — no Reset: buf still holds the last request's data; and we rely on it persisting
buf := bufPool.Get().(*bytes.Buffer)
buf.WriteString(s) // appends to stale contents
out := buf.String()
bufPool.Put(buf)

// RIGHT — reset on the way out; never assume the item (or anything in it) survives
buf := bufPool.Get().(*bytes.Buffer)
buf.Reset()            // clear whatever the previous user left
defer bufPool.Put(buf) // return for reuse; the GC may also just drop it
buf.WriteString(s)
out := buf.String()
```

*Source: [sync — Pool](https://pkg.go.dev/sync#Pool). Depth: SKILL §9; allocation technique in `go-performance`.*

---

## 10. `sync.Once` misused for per-key initialization

**The problem:** The model wants "initialize each key once" and reaches for `sync.Once` — but one `Once`
performs exactly one action total: "if once.Do(f) is called multiple times, only the first call will
invoke f" ([sync](https://pkg.go.dev/sync#Once.Do)). Used for per-key init, the first key initializes and
every other key is silently skipped. Per-key one-time init is a `map` guarded by a `Mutex` (or a
`map[K]*sync.Once` if each key genuinely needs its own once).

```go
// WRONG — one Once for all keys: only the first key ever initializes
type Registry struct {
	once sync.Once
	m    map[string]*Conn
}
func (r *Registry) Get(k string) *Conn {
	r.once.Do(func() { r.m[k] = dial(k) }) // runs once, for one key, ever
	return r.m[k]
}

// RIGHT — a Mutex-guarded map does per-key lazy init correctly
type Registry struct {
	mu sync.Mutex
	m  map[string]*Conn
}
func (r *Registry) Get(k string) *Conn {
	r.mu.Lock()
	defer r.mu.Unlock()
	if c, ok := r.m[k]; ok {
		return c
	}
	c := dial(k)
	r.m[k] = c
	return c
}
```

*Source: [sync — Once.Do](https://pkg.go.dev/sync#Once.Do). Depth: SKILL §6.*
