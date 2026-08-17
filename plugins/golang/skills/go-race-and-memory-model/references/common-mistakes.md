# Common Go Data-Race & Memory-Model Mistakes
## Contents

- [1. Concurrent map write — a fatal crash, not a stale read](#1-concurrent-map-write-a-fatal-crash-not-a-stale-read)
- [2. time.Sleep used as synchronization](#2-timesleep-used-as-synchronization)
- [3. Unprotected shared counter (c.n++ from many goroutines)](#3-unprotected-shared-counter-cn-from-many-goroutines)
- [4. Reading a flag written by another goroutine without atomics](#4-reading-a-flag-written-by-another-goroutine-without-atomics)
- [5. "It passed once, so it's fine"](#5-it-passed-once-so-its-fine)
- [6. Not running -race in CI](#6-not-running--race-in-ci)
- [7. Appending to a shared slice from multiple goroutines](#7-appending-to-a-shared-slice-from-multiple-goroutines)
- [8. Double-checked locking without atomics](#8-double-checked-locking-without-atomics)
- [9. Capturing a loop/shared variable by reference in a goroutine](#9-capturing-a-loopshared-variable-by-reference-in-a-goroutine)
- [10. Flaky concurrency test "fixed" by sleeping instead of synctest](#10-flaky-concurrency-test-fixed-by-sleeping-instead-of-synctest)


False-confidence patterns in LLM-generated concurrent Go, each with wrong/right code and a
primary-source citation. The policy root (`go-idiomatic-discipline`) bans fighting the language; this
file holds the race-detection depth. Every RIGHT example below is from a module that builds clean and
passes `go test -race` on Go 1.26; every WRONG example reproduces a real race or crash. The *fixes*
themselves (Mutex/atomic mechanics, channel mechanics) are owned by `go-sync-primitives` and
`go-channels-select` — this file shows the smallest correct fix and routes the depth there.

---

## 1. Concurrent map write — a fatal crash, not a stale read

**The problem:** The model assumes a `map` write is "just a memory write" and lets two goroutines write
one map. Go maps are not safe for concurrent write, and the runtime does not give you a corrupted value
— it aborts the process with `fatal error: concurrent map writes`, which `recover` cannot catch. This is
the memory model's licensed reaction to a race: "An implementation may always react to a data race by
reporting the race and terminating the program" ([Memory Model](https://go.dev/ref/mem)).

```go
// WRONG — concurrent writes to a shared map; crashes with "fatal error: concurrent map writes"
m := map[string]int{}
for _, k := range keys {
	go func(k string) { m[k]++ }(k) // data race → fatal, unrecoverable
}

// RIGHT — guard the map with a Mutex (the whole critical section, read AND write)
var mu sync.Mutex
m := map[string]int{}
for _, k := range keys {
	go func(k string) {
		mu.Lock()
		m[k]++
		mu.Unlock()
	}(k)
}
```

*Source: [Memory Model](https://go.dev/ref/mem). Depth: SKILL §2, §8; `sync.Map` and Mutex mechanics in `go-sync-primitives`.*

---

## 2. `time.Sleep` used as synchronization

**The problem:** The model waits for a goroutine to "finish" by sleeping, then reads what it wrote.
Sleeping establishes no happens-before edge — only a synchronization op does ("the happens before
relation is ... the union of the sequenced before and synchronized before relations"
([Memory Model](https://go.dev/ref/mem))). The read is still a race; the sleep just lowers the odds you
observe it, which is worse than failing loudly.

```go
// WRONG — sleep "long enough", then read result; still a data race on result
var result int
go func() { result = compute() }()
time.Sleep(100 * time.Millisecond) // not a happens-before edge
use(result)                        // racy read

// RIGHT — a channel receive is synchronized-before the send, so result is visible
ch := make(chan int)
go func() { ch <- compute() }()
use(<-ch)
```

*Source: [Memory Model](https://go.dev/ref/mem). Depth: SKILL §3; channel happens-before in `go-channels-select`.*

---

## 3. Unprotected shared counter (`c.n++` from many goroutines)

**The problem:** `n++` is a read-modify-write, not one atomic step. Run from N goroutines with no
synchronization, increments are lost and the access is a data race — the canonical one `-race` reports.
Enlarging the value type or adding a `time.Sleep` does nothing.

```go
// WRONG — racy increment; final value is < N and -race reports WARNING: DATA RACE
type Counter struct{ n int }
func (c *Counter) Inc() { c.n++ } // concurrent read+write of c.n

// RIGHT — atomic.Int64: every Add synchronizes-before every later Load
type Counter struct{ n atomic.Int64 }
func (c *Counter) Inc()         { c.n.Add(1) }
func (c *Counter) Value() int64 { return c.n.Load() }
```

*Source: [sync/atomic](https://pkg.go.dev/sync/atomic); [Memory Model](https://go.dev/ref/mem). Depth: SKILL §2, §5; atomic types in `go-sync-primitives`.*

---

## 4. Reading a flag written by another goroutine without atomics

**The problem:** A worker sets a plain `bool` to signal "stop" or "ready," and another goroutine reads
it in a loop. A plain read is neither atomic nor ordered: the reader may never observe the write (the
compiler can hoist the read out of the loop) or may observe a torn value. The fix is an `atomic.Bool`
or a channel.

```go
// WRONG — plain bool shared across goroutines; racy, may spin forever
var ready bool
go func() { setup(); ready = true }()
for !ready { /* compiler may hoist !ready; never observes the write */ }

// RIGHT — atomic.Bool makes both accesses synchronizing
var ready atomic.Bool
go func() { setup(); ready.Store(true) }()
for !ready.Load() {
}
```

*Source: [sync/atomic](https://pkg.go.dev/sync/atomic). Depth: SKILL §3; for a one-shot signal prefer `close(chan)`, see `go-channels-select`.*

---

## 5. "It passed once, so it's fine"

**The problem:** The model runs the test, sees green, and concludes the concurrent code is correct. A
data race is timing-dependent; a racy program "can exhibit non-sequentially consistent executions"
([Memory Model](https://go.dev/ref/mem)) on the run that matters while passing every run before it. A
green test *without* `-race` only proves one interleaving works.

```go
// WRONG (process, not code) — proof of correctness:
//   go test ./...        # green, ship it

// RIGHT — exercise the concurrent paths under the detector, as a required gate:
//   go test -race ./...  # green here means: no race was observed on the executed paths
```

*Source: [Memory Model](https://go.dev/ref/mem); [Race Detector article](https://go.dev/doc/articles/race_detector). Depth: SKILL §4.*

---

## 6. Not running `-race` in CI

**The problem:** Tests run with `-race` locally "sometimes" but the CI pipeline runs plain `go test`,
so no race is ever caught automatically. The detector "will not issue false positives"
([Race Detector](https://go.dev/blog/race-detector)) and is the highest-value automated concurrency
check — but only if it actually runs, against the concurrent paths.

```yaml
# WRONG — CI never instruments; races merge freely
- run: go test ./...

# RIGHT — race gate on every push; point it at integration/load tests that exercise concurrency
- run: go test -race ./...
```

*Source: [Race Detector](https://go.dev/blog/race-detector). Depth: SKILL §6; CI wiring owned by `go-tooling-and-static-analysis`.*

---

## 7. Appending to a shared slice from multiple goroutines

**The problem:** The model fans work out to goroutines that each `append` to one shared slice. `append`
reads the length, writes the element, and writes back the new length — concurrently that races on both
the header and the backing array, dropping or corrupting elements. Collect per-goroutine and merge, or
guard with a Mutex, or send results over a channel.

```go
// WRONG — concurrent append to a shared slice; racy length + backing array
var out []Result
for _, j := range jobs {
	go func(j Job) { out = append(out, process(j)) }(j) // data race on out
}

// RIGHT — each goroutine writes its own index (disjoint memory, no race), then read after Wait
out := make([]Result, len(jobs))
var wg sync.WaitGroup
for i, j := range jobs {
	wg.Add(1)
	go func(i int, j Job) {
		defer wg.Done()
		out[i] = process(j) // distinct elements: no overlapping access
	}(i, j)
}
wg.Wait()
```

*Source: [Memory Model](https://go.dev/ref/mem). Depth: SKILL §8; channel-collect alternative in `go-channels-select`.*

---

## 8. Double-checked locking without atomics

**The problem:** The model writes a "fast path" that reads a `done`/`initialized` flag *outside* the
lock and only locks on the slow path. The unlocked read races the locked write — classic broken
double-checked locking. The memory model gives the unlocked read no ordering against the write. Use
`sync.Once`, whose "completion of a single call of f() ... is synchronized before the return of any
call" ([Memory Model](https://go.dev/ref/mem)), or an `atomic`.

```go
// WRONG — unlocked read of `inited` races the locked write
var (
	mu     sync.Mutex
	inited bool
	val    *Config
)
func get() *Config {
	if !inited { // racy read, outside the lock
		mu.Lock()
		if !inited {
			val = load()
			inited = true
		}
		mu.Unlock()
	}
	return val
}

// RIGHT — sync.Once does the double-checking correctly, with the happens-before edge built in
var (
	once sync.Once
	val  *Config
)
func get() *Config {
	once.Do(func() { val = load() })
	return val
}
```

*Source: [Memory Model](https://go.dev/ref/mem). Depth: SKILL §3, §8; `sync.Once`/`OnceValue` in `go-sync-primitives`.*

---

## 9. Capturing a loop/shared variable by reference in a goroutine

**The problem:** A goroutine closes over a variable that another goroutine (or the next loop iteration)
mutates, so they race on it. Since Go 1.22 the `for`-loop variable is per-iteration, which fixes the
classic loop-capture bug, but capturing an *outer* mutable variable still races. Pass the value as an
argument (a copy) or use a local.

```go
// WRONG — both the goroutine and main mutate/read `i` concurrently
i := 0
go func() { use(i) }() // racy read of i ...
i++                    // ... concurrent with this write

// RIGHT — pass the value; the goroutine gets its own copy, no shared access
i := 0
go func(i int) { use(i) }(i)
i++
```

*Source: [Memory Model](https://go.dev/ref/mem). Depth: SKILL §3; goroutine lifetime in `go-concurrency-goroutines`.*

---

## 10. Flaky concurrency test "fixed" by sleeping instead of `synctest`

**The problem:** A test of timeout/retry logic sleeps for real wall-clock time to let timers fire, so it
is slow and flaky (the sleep is sometimes too short on a loaded CI box). `testing/synctest` (stable in
1.25) runs the test in a bubble with a fake clock that "moves forward instantaneously if all goroutines
in the bubble are blocked" ([Go 1.25](https://go.dev/doc/go1.25)) — deterministic and instant.

```go
// WRONG — real sleep; slow, and flaky when CI is slower than the margin
func TestRetry(t *testing.T) {
	start := time.Now()
	go runWithTimeout(time.Second)
	time.Sleep(2 * time.Second) // hope it fired; sometimes it hasn't
	_ = start
}

// RIGHT — synctest: fake clock, deterministic, no real waiting
func TestRetry(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		done := make(chan struct{})
		go func() { runWithTimeout(time.Second); close(done) }()
		synctest.Wait() // until all bubble goroutines are durably blocked
		<-done
	})
}
```

*Source: [Go 1.25](https://go.dev/doc/go1.25); [testing/synctest](https://pkg.go.dev/testing/synctest). Depth: SKILL §7; synctest as a testing facility owned by `go-testing-advanced`.*
