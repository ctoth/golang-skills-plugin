# Common Performance-Review Mistakes
## Contents

- [1. Blocking a PR over a cold-path micro-optimization](#1-blocking-a-pr-over-a-cold-path-micro-optimization)
- [2. Letting an unbounded goroutine-per-request through](#2-letting-an-unbounded-goroutine-per-request-through)
- [3. Demanding a sync.Pool with no benchmark](#3-demanding-a-syncpool-with-no-benchmark)
- [4. Rewriting clear code as unsafe for unproven speed](#4-rewriting-clear-code-as-unsafe-for-unproven-speed)
- [5. Waving through += string building in a hot loop](#5-waving-through-string-building-in-a-hot-loop)
- [6. Missing a known-size slice/map that's never preallocated](#6-missing-a-known-size-slicemap-thats-never-preallocated)
- [7. Demanding pointer arguments "to avoid copies"](#7-demanding-pointer-arguments-to-avoid-copies)
- [8. Accepting "it's faster" on a single benchmark run](#8-accepting-its-faster-on-a-single-benchmark-run)
- [9. Flagging performance on a path of unknown hotness](#9-flagging-performance-on-a-path-of-unknown-hotness)
- [10. Conflating a scaling bug with a micro-opt in tone](#10-conflating-a-scaling-bug-with-a-micro-opt-in-tone)


Review-behavior anti-patterns — how an LLM reviewer fails when judging Go *for performance*. Unlike
the other `go-perf-*` reference files, the wrong/right contrast here is **reviewer behavior**, not
code: what comment to leave, what to block, what to let through. The two failure modes mirror
`go-idiomatic-discipline`'s dual axis — too lax (premature pessimization slips through) and too zealous
(premature optimization gets mandated). Code in RIGHT examples builds clean under `gofmt`, `go vet`,
and `go test` on Go 1.26. The skill (`go-perf-code-review`) owns the decision rule; this file holds the
recurring failures. Each specific fix routes to its `go-perf-*` leaf.

---

## 1. Blocking a PR over a cold-path micro-optimization

**The problem:** The reviewer flags a `fmt.Sprintf` in a config-file parser that runs once at startup
and asks for a `strconv` rewrite, blocking the PR. This is the premature-optimization police: Amdahl's
law says "doubling speed in a routine consuming 5% of runtime yields only 2.5% total improvement"
([go-perfbook](https://github.com/dgryski/go-perfbook)), and startup parsing is far under 5%. The cost
(reviewer time, author churn, a less-obvious line) buys nothing.

```text
# WRONG — review comment on one-shot startup code
"Blocking: replace this fmt.Sprintf with strconv.Itoa + concatenation for performance."

# RIGHT — recognize the cold path; at most a non-blocking nit, usually nothing
"This is startup config parsing (runs once) — clarity wins here, fmt.Sprintf is fine. No change needed."
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook) (Amdahl, cold-path guard). Depth: SKILL §2, §6.*

---

## 2. Letting an unbounded goroutine-per-request through

**The problem:** The diff spawns `go handle(req)` for every inbound item with no limit, and the
reviewer approves it as "idiomatic concurrency." Under load this is an OOM/overload bug, not a
micro-opt — the kind of issue "not apparent on your laptop [but] visible once deployed" at
"250k reqs/second on a 40 core server" ([go-perfbook](https://github.com/dgryski/go-perfbook)).
Unbounded fan-out is a real blocker the reviewer must catch.

```text
# WRONG — approve unbounded fan-out
"LGTM, goroutines are cheap."   # they're ~2KB each, but a million in flight is not cheap

# RIGHT — flag it as a scaling bug, route the fix
"Blocking: this spawns one goroutine per request with no bound — it'll OOM under load.
 Bound the fan-out (errgroup.SetLimit or a worker pool). See go-perf-worker-pools-throughput."
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook). Depth: SKILL §3, §5. Routes: `go-perf-worker-pools-throughput`.*

---

## 3. Demanding a sync.Pool with no benchmark

**The problem:** The reviewer sees per-request buffer allocation and requires a `sync.Pool` "to reduce
GC pressure," with no profile showing GC is a cost. A pool adds Reset discipline and a
grown-buffer retention hazard, and optimization "generally comes at the cost of readability"
([go-perfbook](https://github.com/dgryski/go-perfbook)). Mandating it unmeasured is paying complexity
for an unproven win.

```text
# WRONG — mandate a pool on suspicion
"Please wrap this []byte in a sync.Pool to cut allocations."

# RIGHT — ask for evidence, route the measurement
"Is this on a hot path, and do we have a heap profile showing GC pressure here? If so a sync.Pool
 could help (go-perf-sync-pool) — but let's measure first (go-perf-methodology) before adding the
 Reset/cap-check complexity. If it's not hot, the plain allocation is clearer."
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook); [CodeReviewComments](https://go.dev/wiki/CodeReviewComments#receiver-type) ("profiling first"). Depth: SKILL §4, §7. Routes: `go-perf-sync-pool`, `go-perf-methodology`.*

---

## 4. Rewriting clear code as unsafe for unproven speed

**The problem:** The reviewer asks the author to replace a clear `[]byte`→`string` conversion with
`unsafe.String`, or to hand-vectorize a loop, to "save the copy" — with no benchmark. `unsafe`/SIMD
bypass bounds checks and the race detector and are go-perfbook's *last* tier ("be dangerous"), reached
only after algorithm and Go-level tweaks ([go-perfbook](https://github.com/dgryski/go-perfbook)).
Opening with it inverts the order.

```text
# WRONG — open the review with the nuclear option
"Use unsafe.String here to avoid the allocation."

# RIGHT — keep it safe unless measurement forces the escape hatch
"The safe conversion is correct and clear. unsafe.String only earns its risk if a profile shows this
 copy is a real cost and the lifetime is provably safe — see go-perf-simd / go-perf-strings-bytes-zerocopy.
 Not for this PR."
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook) (be reasonable/deliberate/dangerous). Depth: SKILL §4. Routes: `go-perf-simd`, `go-perf-strings-bytes-zerocopy`.*

---

## 5. Waving through `+=` string building in a hot loop

**The problem:** The diff builds a response body with `s += chunk` inside a loop over many items and
the reviewer approves it — missing a free win. Repeated `+=` is quadratic copying; `strings.Builder`
is the same line count and linear. This is the axis-1 failure: the faster code is *equally* clear, so
there is no tradeoff to weigh. "Premature pessimization is when you write code that is slower than it
needs to be … when equivalently complex code would be faster" ([go-perfbook](https://github.com/dgryski/go-perfbook), quoting Sutter).

```go
// WRONG (the author's code the reviewer approved) — quadratic on a hot path
var s string
for _, chunk := range chunks {
	s += chunk
}

// RIGHT (what the reviewer should suggest) — same clarity, linear
var b strings.Builder
b.Grow(estimatedSize)
for _, chunk := range chunks {
	b.WriteString(chunk)
}
s := b.String()
```

Review comment: "Free win: `+=` in this loop is `O(n²)` copying — `strings.Builder` is linear and the
same line count. See `go-perf-strings-bytes-zerocopy`."

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook) (premature pessimization). Depth: SKILL §3. Routes: `go-perf-strings-bytes-zerocopy`.*

---

## 6. Missing a known-size slice/map that's never preallocated

**The problem:** The author appends into a slice (or fills a map) whose final size is known from a
`len()` in scope, with no capacity hint, and the reviewer doesn't mention it. Each grow reallocates and
copies; preallocation is one extra argument and *clearer* about intent. A free win passed over.

```go
// WRONG (approved) — repeated grow-and-copy, size was known
out := []Result{}
for _, in := range inputs {     // len(inputs) is right there
	out = append(out, transform(in))
}

// RIGHT (reviewer's suggestion) — one prealloc, no grow churn
out := make([]Result, 0, len(inputs))
for _, in := range inputs {
	out = append(out, transform(in))
}
```

Review comment: "`len(inputs)` is known — `make([]Result, 0, len(inputs))` skips the repeated
grow-and-copy. Free win. See `go-perf-slices`." (Same for `make(map[K]V, n)` — `go-perf-maps`.)

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook) (don't do unnecessary extra work). Depth: SKILL §3. Routes: `go-perf-slices`, `go-perf-maps`.*

---

## 7. Demanding pointer arguments "to avoid copies"

**The problem:** The reviewer asks the author to change `func f(p Point)` (a tiny struct) to
`func f(p *Point)` "to avoid copying," with no profile. Code Review Comments is explicit: "Don't pass
pointers as function arguments just to save a few bytes"
([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#pass-values)), and a pointer can *force* a
heap escape — making it slower and adding GC scan work. The reviewer guessed wrong *and* mandated it.

```text
# WRONG — pointer-everything on a hunch
"Pass *Point instead of Point to avoid the copy."

# RIGHT — leave the value; if it's truly hot, ask for escape analysis
"A small struct value is fine here and avoids a heap escape. If this is a measured hot path, run
 go build -gcflags=-m (go-perf-escape-analysis) before switching — a pointer can be slower, not faster."
```

*Source: [CodeReviewComments](https://go.dev/wiki/CodeReviewComments#pass-values). Depth: SKILL §4, §5. Routes: `go-perf-escape-analysis`.*

---

## 8. Accepting "it's faster" on a single benchmark run

**The problem:** The PR description says "20% faster" backed by one `go test -bench` run each, and the
reviewer accepts the claim. n=1 has no statistical power — frequency scaling, GC, and scheduling swamp
the delta. The reviewer should gate the *claim* the same way they'd gate a change: "each benchmark
should be run at least 10 times," and benchstat reports `~` when there's no real difference
([benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat)).

```text
# WRONG — take the number at face value
"Nice, 20% faster, approved."

# RIGHT — ask for the rigor before the claim lands
"Can you back the 20% with n≥10 + benchstat (PR vs base on the same runner)? One run is inside the
 noise. If benchstat says ~, the added complexity isn't buying anything. See go-perf-methodology."
```

*Source: [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat). Depth: SKILL §5, §7. Routes: `go-perf-methodology`.*

---

## 9. Flagging performance on a path of unknown hotness

**The problem:** The reviewer assumes a function is hot and demands optimizations without knowing the
call rate — applying hot-path standards to what might be cold init code. The reviewer's own "measure
first" is: establish that the path is hot *before* the perf lens applies. Rob Pike's rule reaches the
reviewer too — "you can't tell where a program is going to spend its time"
([Pike](https://www.lysator.liu.se/c/pikestyle.html)).

```text
# WRONG — flag on assumed hotness
"This allocation will kill performance, rewrite it."   # is this even on a hot path?

# RIGHT — ask the question that decides whether §3 applies
"Is this on a hot path / in a library API, or one-off setup? If it's hot, here's the free win; if it's
 cold, the current version is clearer and I'd leave it."
```

*Source: [Pike, Notes on Programming in C](https://www.lysator.liu.se/c/pikestyle.html). Depth: SKILL §6.*

---

## 10. Conflating a scaling bug with a micro-opt in tone

**The problem:** The reviewer files "unbounded goroutine fan-out" and "missing slice prealloc" as the
same severity — either blocking both (zealous) or soft-pedaling both (lax). They're different classes:
unbounded concurrency is a correctness/overload bug that *blocks*; a missing prealloc is a free-win
*suggestion*. Flattening the tone makes the reviewer either obstructive or negligent.

```text
# WRONG — same register for both
"Two perf nits: bound the goroutines, and prealloc the slice."   # one is a blocker, one is optional

# RIGHT — severity matches the class
"Blocking: unbounded goroutine-per-request will OOM under load — bound it (go-perf-worker-pools-throughput).
 Non-blocking nit: len is known, so make([]T,0,n) is a free win (go-perf-slices) — optional."
```

*Source: SKILL §3, §7 (free win vs scaling bug). Depth: SKILL §7.*
