# Common OS-Tooling Mistakes
## Contents

- [1. Dropping to perf before trying pprof](#1-dropping-to-perf-before-trying-pprof)
- [2. Optimizing a hot loop's arithmetic when the real cost is a memory stall](#2-optimizing-a-hot-loops-arithmetic-when-the-real-cost-is-a-memory-stall)
- [3. Reading a flame graph's x-axis as elapsed time](#3-reading-a-flame-graphs-x-axis-as-elapsed-time)
- [4. Not knowing pprof has its own flame graph (installing extra tooling needlessly)](#4-not-knowing-pprof-has-its-own-flame-graph-installing-extra-tooling-needlessly)
- [5. Blaming the algorithm for a non-scaling parallel benchmark instead of checking false sharing](#5-blaming-the-algorithm-for-a-non-scaling-parallel-benchmark-instead-of-checking-false-sharing)
- [6. Claiming a bufio fix worked without counting syscalls](#6-claiming-a-bufio-fix-worked-without-counting-syscalls)
- [7. Using strace to time a hot path](#7-using-strace-to-time-a-hot-path)
- [8. Reporting perf/benchmark numbers from an unpinned machine](#8-reporting-perfbenchmark-numbers-from-an-unpinned-machine)
- [9. Profiling Go under perf with broken stacks (no frame pointers / preemption noise)](#9-profiling-go-under-perf-with-broken-stacks-no-frame-pointers-preemption-noise)


OS-level performance tooling is the layer *beneath* Go's own diagnostics — Linux `perf`, flame graphs,
`perf c2c`, bpftrace/bcc, `strace`, perflock. LLMs reach for it at the wrong time (too early, or never),
misread its output, or confuse a Go-native tool with an OS one. Each entry has a wrong/right contrast and
a primary-source citation. Commands shown are shell (gofmt N/A); any Go is gofmt-clean on Go 1.26. The
skill (`go-perf-os-tooling`) owns the decision layer; this file holds the recurring failures.

---

## 1. Dropping to `perf` before trying pprof

**The problem:** Asked to profile a Go service, the model immediately reaches for `perf record`, which
needs root/kernel config and (without setup) attributes raw addresses, when a Go CPU profile would have
answered the question with Go symbols and zero privilege. OS tooling is for what pprof is *blind* to —
kernel/native time, hardware counters, cache coherence — not the first move.

```sh
# WRONG — perf as the default profiler for a pure-Go hot path
sudo perf record -g ./server && sudo perf report

# RIGHT — Go-native first; it needs no root and knows Go symbols
go test -run='^$' -bench=. -cpuprofile=cpu.prof
go tool pprof -http=:8080 cpu.prof   # drop to perf only if the cost is in the kernel/native layer
```

*Source: [Diagnostics](https://go.dev/doc/diagnostics) (perf is for cgo/SWIG/kernel insight). Depth: SKILL §2. Routes: `go-perf-pprof-profiling`.*

---

## 2. Optimizing a hot loop's arithmetic when the real cost is a memory stall

**The problem:** A CPU profile shows a function hot, so the model micro-tunes its math — but the function
is *stalled on memory*, not computing. `perf stat` exposes it: low IPC means wasted cycles. "Higher IPC
values mean higher instruction throughput, and lower values indicate more stall cycles"
([Gregg](https://www.brendangregg.com/perf.html)).

```sh
# WRONG — "this loop is hot, let me shave an instruction"  (IPC is 0.4 — it's memory-bound)

# RIGHT — read IPC + cache misses first, then fix the actual cause
perf stat -d ./bench
#   instructions # 0.41 insns per cycle   ← stalled, not compute-bound
#   LLC-load-misses # 41% of all LL-cache hits  ← cache-unfriendly layout is the cost
#   → fix data layout (SoA, pointer-free, padding), not the arithmetic
```

*Source: [Gregg, perf.html](https://www.brendangregg.com/perf.html). Depth: SKILL §1. Routes: `go-perf-data-oriented-layout`, `go-perf-struct-layout`.*

---

## 3. Reading a flame graph's x-axis as elapsed time

**The problem:** The model sees a wide box far to the right of a flame graph and concludes "that ran last"
or "that took the longest wall-clock stretch." The x-axis encodes neither order nor time. "The x-axis
shows the stack profile population, sorted alphabetically (**it is not the passage of time**)"; "the wider
a frame is, the more often it was present in the stacks" ([Gregg](https://www.brendangregg.com/flamegraphs.html)).

```text
# WRONG — "encodeJSON is on the right, so it runs at the end of the request"
#   (left-to-right is alphabetical; width = sample count, i.e. share of on-CPU time)

# RIGHT — read WIDTH for cost, not position; the widest tower is the hot path
#   top edge = on-CPU frame; everything beneath it is its caller ancestry
```

*Source: [Gregg, flamegraphs.html](https://www.brendangregg.com/flamegraphs.html). Depth: SKILL §3.*

---

## 4. Not knowing pprof has its own flame graph (installing extra tooling needlessly)

**The problem:** The model wants a flame graph for a Go CPU profile and reaches for the perf →
`stackcollapse-perf.pl` → `flamegraph.pl` pipeline — unnecessary when pprof renders one natively. The
`-http` UI has a Flame Graph view where "the width of each box is proportional to the sum of the sample
value of profile samples where that frame was present on the call stack"
([pprof doc/README](https://github.com/google/pprof/blob/main/doc/README.md)).

```sh
# WRONG — full FlameGraph pipeline for a profile pprof already holds
go tool pprof -raw cpu.prof | stackcollapse-go.pl | flamegraph.pl > out.svg

# RIGHT — pprof's built-in flame graph, no extra tools
go tool pprof -http=:8080 cpu.prof   # View menu → Flame Graph
```

Use Gregg's FlameGraph pipeline when you need **kernel/native** frames from `perf record` that pprof
can't capture — that's its niche, not pure-Go profiles.

*Source: [pprof README](https://github.com/google/pprof). Depth: SKILL §3. Routes: `go-perf-pprof-profiling`.*

---

## 5. Blaming the algorithm for a non-scaling parallel benchmark instead of checking false sharing

**The problem:** A benchmark that should scale with `GOMAXPROCS` flatlines, and the model rewrites the
algorithm — when the cause is **false sharing**, two cores writing independent fields on one cache line.
`perf c2c` proves it: it does "Shared Data C2C/HITM analysis ... track down the cacheline contentions,"
ranking lines by "highest number of HITM accesses" ([perf-c2c](https://man7.org/linux/man-pages/man1/perf-c2c.1.html)).

```sh
# WRONG — "the sharded counter doesn't scale, the sharding must be wrong"  (rewrites the algorithm)

# RIGHT — confirm the cache-coherence cause before changing the design
perf c2c record -a -- sleep 10
perf c2c report   # a single cacheline topping the HITM list, two offsets, two threads → false sharing
#   → fix: pad the hot fields to a cache line (cpu.CacheLinePad), not the algorithm
```

*Source: [perf-c2c man](https://man7.org/linux/man-pages/man1/perf-c2c.1.html). Depth: SKILL §4. Routes: `go-perf-false-sharing`.*

---

## 6. Claiming a `bufio` fix worked without counting syscalls

**The problem:** The model wraps a writer in `bufio` and asserts "fewer syscalls now" with no evidence —
or never realizes the *original* code did one `write(2)` per call because a CPU profile (on-CPU only)
never showed the syscall cost. `strace -c` "Counts time, calls, and errors for each system call and
report a summary on program exit" ([strace](https://man7.org/linux/man-pages/man1/strace.1.html)).

```sh
# WRONG — "I added bufio, so it's faster"  (no measurement; CPU profile can't see the syscalls)

# RIGHT — count write(2) before and after; the count IS the proof
strace -f -c ./server-unbuffered   # write: 100000 calls
strace -f -c ./server-buffered     # write:    782 calls  ← the fix, demonstrated
```

*Source: [strace man](https://man7.org/linux/man-pages/man1/strace.1.html). Depth: SKILL §5. Routes: `go-perf-buffered-io`.*

---

## 7. Using `strace` to *time* a hot path

**The problem:** The model runs `strace -T` (or `-c`'s time column) to measure how long syscalls take on a
hot path and trusts the numbers. `strace` uses ptrace, stopping the process on every syscall — the
overhead can dwarf the syscall itself, so its *timings* are distorted even though its *counts* are exact.

```sh
# WRONG — strace to measure syscall latency on a throughput-critical path
strace -T -f ./server   # per-syscall times inflated by ptrace stop overhead

# RIGHT — count with strace; measure latency with low-overhead eBPF
strace -f -c ./server                                   # exact COUNTS
bpftrace -e 'kprobe:vfs_read { @start[tid]=nsecs }
  kretprobe:vfs_read /@start[tid]/ {
    @ns[comm]=hist(nsecs-@start[tid]); delete(@start[tid]) }'   # honest TIMINGS
```

*Source: [bpftrace](https://www.brendangregg.com/blog/2019-08-19/bpftrace.html) (minimal overhead). Depth: SKILL §5.*

---

## 8. Reporting `perf`/benchmark numbers from an unpinned machine

**The problem:** The model runs `perf stat` or a benchmark on a laptop with turbo on and a browser open,
and reports the delta. Frequency scaling alone moves the *same* code 20%+ run-to-run. perflock pins both:
exclusive mode "prevents any other perflock'd command from running" (serializing), and `-governor`
(default 90%) holds the clock "between the min and max" ([perflock](https://github.com/aclements/perflock)).

```sh
# WRONG — turbo on, noisy neighbors, one run → "8% faster"
go test -bench=. -count=1

# RIGHT — serialize + pin the clock, then n≥10 for a real A/B
perflock -governor 90% go test -run='^$' -bench=. -count=10 > new.txt
```

*Source: [perflock](https://github.com/aclements/perflock). Depth: SKILL §6. Routes: `go-perf-benchmarking-statistics`.*

---

## 9. Profiling Go under `perf` with broken stacks (no frame pointers / preemption noise)

**The problem:** The model strips frame pointers (or builds for an arch/config that omits them), then
`perf report` shows truncated, unattributable stacks. "Always compile with frame pointers. Omitting frame
pointers is an evil compiler optimization that breaks debuggers" ([Gregg](https://www.brendangregg.com/perf.html)).
Go keeps frame pointers on by default — don't disable them, and use `--call-graph dwarf` as the fallback.

```sh
# WRONG — frame pointers omitted; perf stacks are 1 frame deep and useless
perf record -g ./server   # most samples: "[unknown]"

# RIGHT — keep Go's default frame pointers (don't strip them); dwarf unwinding as fallback
perf record -F 99 -g ./server                 # Go stacks unwind by default on amd64/arm64
perf record -F 99 --call-graph dwarf ./server # alternative when FPs are unavailable
#   [VERIFY] if preemption-signal noise appears, try GODEBUG=asyncpreemptoff=1 (undocumented for perf)
```

*Source: [Gregg, perf.html](https://www.brendangregg.com/perf.html); [Diagnostics](https://go.dev/doc/diagnostics). Depth: SKILL §2.*
