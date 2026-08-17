# False Sharing — Common LLM Mistakes
## Contents

- [1. Packing per-core counters adjacently](#1-packing-per-core-counters-adjacently)
- [2. Blaming the algorithm when a parallel structure won't scale](#2-blaming-the-algorithm-when-a-parallel-structure-wont-scale)
- [3. Not knowing cpu.CacheLinePad exists — hand-rolling fragile padding](#3-not-knowing-cpucachelinepad-exists-hand-rolling-fragile-padding)
- [4. Hardcoding 64 — under-padding arm64](#4-hardcoding-64-under-padding-arm64)
- [5. Padding read-only / read-mostly data](#5-padding-read-only-read-mostly-data)
- [6. Over-padding every struct by reflex](#6-over-padding-every-struct-by-reflex)
- [7. "Fixing" false sharing with a single-goroutine benchmark](#7-fixing-false-sharing-with-a-single-goroutine-benchmark)
- [8. Padding when the right fix is reordering (struct-layout, not false-sharing)](#8-padding-when-the-right-fix-is-reordering-struct-layout-not-false-sharing)


Wrong/right pairs for false sharing in Go. Every fix is gated on a profile (`go-perf-methodology`); padding without measurement is itself a mistake. Cache-line facts are cited to the Go tree (`src/internal/cpu/cpu_*.go`, `src/sync/pool.go`, `src/runtime/*`).

---

## 1. Packing per-core counters adjacently

**Wrong** — eight 8-byte counters share every 64-byte line, so "independent" shards bounce one line.

```go
type Counter struct {
	shards [256]atomic.Uint64 // 8B stride: shards 0..7 live on one line
}
```

**Right** — give each shard its own line.

```go
type shard struct {
	n atomic.Uint64
	_ cpu.CacheLinePad // golang.org/x/sys/cpu
}
type Counter struct{ shards [256]shard }
```

The runtime does exactly this where two hot fields must not share a line: `_ cpu.CacheLinePad // prevents false-sharing between full and empty` (`src/runtime/mgc.go`, the GC `workType`).

---

## 2. Blaming the algorithm when a parallel structure won't scale

**Wrong** — "the hash is bad" / "atomics are slow" / "rewrite the sharding." Throughput is flat from 1→8 cores and the CPU profile looks clean, so the layout is never suspected.

**Right** — flat or negative scaling with an *innocent* CPU profile is the false-sharing signature, because the cost is off-CPU coherence traffic, not instructions. Confirm with `perf c2c` (HITM events) or cache-miss counters before touching the algorithm (`go-perf-os-tooling`), then pad and re-run the `-cpu` sweep.

---

## 3. Not knowing `cpu.CacheLinePad` exists — hand-rolling fragile padding

**Wrong** — a magic literal, undocumented and wrong on arm64.

```go
type shard struct {
	n   atomic.Uint64
	pad [56]byte // "to fill a cache line" — only on a 64-byte arch
}
```

**Right** — use the standard, arch-aware type.

```go
type shard struct {
	n atomic.Uint64
	_ cpu.CacheLinePad
}
```

"CacheLinePad is used to pad structs to avoid false sharing." (`src/internal/cpu/cpu.go`); the public mirror is `golang.org/x/sys/cpu`.

---

## 4. Hardcoding 64 — under-padding arm64

**Wrong** — assumes a 64-byte line everywhere.

```go
_ [64]byte // arm64 cache lines are 128 bytes — this still false-shares
```

**Right** — let the pad track `GOARCH`, or pad to a common multiple as the runtime does.

```go
_ cpu.CacheLinePad // 64 on amd64, 128 on arm64, 256 on s390x …
```

Per-arch `CacheLinePadSize`: amd64 = 64, arm64 = 128, ppc64 = 128, s390x = 256 (`src/internal/cpu/cpu_x86.go`, `cpu_arm64.go`, `cpu_ppc64x.go`, `cpu_s390x.go`). `sync.Pool` sidesteps the variation by padding to 128: "Prevents false sharing on widespread platforms with 128 mod (cache line size) = 0." (`src/sync/pool.go`).

---

## 5. Padding read-only / read-mostly data

**Wrong** — padding immutable config "to be safe."

```go
type Config struct {
	maxConns int
	_        cpu.CacheLinePad // never written after init — pure waste
}
```

**Right** — only *writes* trigger coherence ping-pong. A line every core only reads stays Shared in all caches and never bounces. Pad only fields that different cores **mutate** concurrently.

---

## 6. Over-padding every struct by reflex

**Wrong** — a `cpu.CacheLinePad` after every field, multiplying memory and cache footprint for contention a profile would show never existed.

**Right** — pad the *one* profile-proven hot per-core field. Sometimes no padding is needed at all: Go removed the per-P padding because "False sharing is now not a worry because p is large enough that its size class is an integer multiple of the cache line size" (`src/runtime/runtime2.go`). Check whether the allocator already separates instances before adding bytes.

---

## 7. "Fixing" false sharing with a single-goroutine benchmark

**Wrong** — `go test -bench=Counter` (default `-cpu=GOMAXPROCS` but one goroutine in the body) shows the same ns/op before and after padding, "proving" padding does nothing.

**Right** — false sharing only manifests under real cross-core writes. Drive it with `b.RunParallel` and sweep cores: `go test -bench=Counter -cpu=1,2,4,8 -count=10`, then benchstat. The win shows up only at high `-cpu`, as a straighter scaling curve (`go-perf-benchmarking-statistics`).

---

## 8. Padding when the right fix is reordering (struct-layout, not false-sharing)

**Wrong** — adding a `cpu.CacheLinePad` between a hot field and an adjacent *cold, single-threaded* field. There is no cross-core write on the cold field, so there is no false sharing to fix — the pad just bloats the struct.

**Right** — when the neighbour is cold rather than concurrently written, *move* it (reorder fields, a `go-perf-struct-layout` job) instead of padding. Padding is for separating two **hot, cross-core-written** fields; reordering is for everything else.
