# Research: `go-perf-methodology` (FOUNDATION skill)

Per-skill research for the deep-peer foundation of the "performant Go" plugin. This skill owns the **measure-first discipline AT DEPTH**: the tool-selection matrix, Brendan Gregg's USE method applied to Go, statistical rigor (why one run lies), micro-vs-macro benchmark tradeoffs, CI regression gating, performance budgets, the order of operations, and reproducible measurement environments. It is the deep peer of the existing `go-performance` overview and the root every other `go-perf-*` skill defers its "should I / how do I know it worked" judgment to.

Target Go: 1.25 (Aug 2025) / 1.26 (Feb 2026). All `[VERIFY]` items flagged inline.

---

## 0. Routing contract (what this skill must NOT repeat)

The existing overview `golang-skills-plugin/.../go-performance/SKILL.md` already owns, at altitude:
- The 3-step loop: **profile/benchmark → change one thing → measure again** (its §1).
- A 6-row tool table (Benchmark / benchstat / CPU profile / heap profile / escape analysis / PGO) — headline only.
- Pike + Knuth quotes (its header), basic benchstat (`-count=10`, `~` vs p-value), basic pprof (`top`/`list`/`web`), escape-analysis intro, alloc-reduction list, PGO intro, free runtime wins.

So `go-perf-methodology` must **echo the loop in one line and then go BELOW it**:
- **OWNS:** the *decision layer* — which diagnostic answers which *question* (and which is blind to which problem); USE method as a saturation/contention discipline; statistical method *at depth* (why n=1 lies, what the U-test/geomean/median actually do conceptually); micro-vs-macro design and *how microbenchmarks mislead*; CI regression gating *philosophy*; performance budgets; reproducible-environment discipline (perflock, governor pinning); the *order of operations* when a real system is slow (goals → profile → algorithm → implementation → re-measure).
- **ROUTES:** high-level loop + altitude tool table → `go-performance`; benchmark *mechanics* (`for b.Loop()`, `ReportAllocs`, `ResetTimer`, `RunParallel`, sink/DCE trap) → `go-testing-advanced`; benchstat *command details* (flags, p-values, geomean usage, sample size, perflock how-to) → `go-perf-benchmarking-statistics`; each specific tool → its own `go-perf-*` skill (pprof → `go-perf-pprof-profiling`, tracer → `go-perf-execution-tracer`, block/mutex → `go-perf-block-mutex-profiles`, GC → `go-perf-gc-tuning`, tail latency → `go-perf-tail-latency`, OS perf/flamegraphs → `go-perf-os-tooling`).

Boundary note: there is deliberate overlap with `go-perf-benchmarking-statistics` (statistics) and `go-perf-os-tooling` (perflock). The methodology skill states the *principle* ("one run lies; pin the machine"); the leaf owns the *commands*. Keep this skill at the level of "which tool, which question, why trust the number," not "here is the benchstat flag."

---

## 1. The diagnostics taxonomy — which tool answers which question

**Source: https://go.dev/doc/diagnostics** (read in full this session). The page is the canonical map and it explicitly partitions diagnostics into **four** categories — an LLM that conflates them picks the wrong tool:

> "Diagnostics solutions can be categorized into the following groups:"
> - **Profiling** — "analyze the complexity and costs of a Go program such as its memory usage and frequently called functions to identify the expensive sections."
> - **Tracing** — "a way to instrument code to analyze latency throughout the lifecycle of a call or user request... Traces can span multiple Go processes."
> - **Debugging** — "allows us to pause a Go program and examine its execution."
> - **Runtime statistics and events** — "provides a high-level overview of the health of Go programs. Spikes/dips of metrics helps us identify changes in throughput, utilization, and performance."

**The single most load-bearing sentence for tool selection** (same page):
> "Note: Some diagnostics tools may interfere with each other. For example, **precise memory profiling skews CPU profiles** and **goroutine blocking profiling affects scheduler trace**. **Use tools in isolation to get more precise info.**"

Why it matters for an LLM: the model will happily ask for `-cpuprofile -memprofile` together, or run a block profile while reading a CPU profile, and then trust both. The doc says don't — run one at a time.

### 1.1 The predefined profiles (verbatim, from the diagnostics page)

| Profile | What it answers | Default? |
|---|---|---|
| **cpu** | "where a program spends its time while actively consuming CPU cycles (as opposed to while sleeping or waiting for I/O)" | on when requested |
| **heap** | "reports memory allocation samples; used to monitor current and historical memory usage, and to check for memory leaks" | on |
| **goroutine** | "stack traces of all current goroutines" (leak / pile-up detection) | on |
| **block** | "where goroutines block waiting on synchronization primitives (including timer channels)" — **"not enabled by default; use `runtime.SetBlockProfileRate`"** | **OFF** |
| **mutex** | "reports the lock contentions. When you think your CPU is not fully utilized due to a mutex contention, use this profile" — **"not enabled by default, see `runtime.SetMutexProfileFraction`"** | **OFF** |
| **threadcreate** | "the sections of the program that lead the creation of new OS threads" | on |

### 1.2 The tracer is NOT a profiler (the #2 LLM mistake)

The diagnostics page draws the line this skill must teach:
> Execution tracer "is useful to: Understand how your goroutines execute. Understand some of the core runtime events such as GC runs. Identify poorly parallelized execution."
> **"However, it is not great for identifying hot spots such as analyzing the cause of excessive memory or CPU usage. Use profiling tools instead first to address them."**

So the decision rule: **"where is the CPU time?" → CPU profile. "what's allocating?" → heap profile. "why is it slow *sometimes* / who is blocked / is it parallelized?" → execution tracer. "which lock/channel is contended?" → block/mutex profile (after enabling it).** A CPU profile is *blind to off-CPU waits* (sleeping, blocked on a lock, waiting on I/O) — reaching for pprof to explain latency/blocking is the canonical wrong-diagnostic error.

### Proposed tool-selection matrix (the skill's centerpiece — deeper than the overview's 6-row table)

| Symptom / question | Right tool | Wrong tool (why) | Routes to |
|---|---|---|---|
| "Is this function faster now?" | Benchmark + benchstat (n≥10) | one run (noise) | go-perf-benchmarking-statistics |
| "Where does CPU time go?" | CPU profile | tracer (not for hot spots) | go-perf-pprof-profiling |
| "What allocates / leaks?" | heap profile (`inuse` vs `alloc`) | CPU profile | go-perf-pprof-profiling |
| "Why slow *sometimes* / tail spikes?" | execution tracer + flight recorder | CPU profile (blind to off-CPU) | go-perf-execution-tracer |
| "Which lock/channel is contended?" | block/mutex profile (enable first!) | CPU profile (off-CPU blind) | go-perf-block-mutex-profiles |
| "Why won't it scale across cores?" | tracer + mutex profile + false-sharing check | benchmark on 1 core | go-perf-execution-tracer / -false-sharing |
| "Does this escape to the heap?" | `go build -gcflags=-m` | heap profile alone | go-perf-escape-analysis |
| "Is the resource saturated?" | USE method (util/sat/errors) | — | this skill |
| "Where is kernel/syscall time?" | Linux `perf`, flame graphs | pprof (can't see kernel) | go-perf-os-tooling |

---

## 2. CPU profiling is *sampled* — the statistical floor for "where is the time"

**Source: https://go.dev/blog/pprof** ("Profiling Go Programs"). The methodology point: a profile is itself a *statistical sample*, not ground truth, and it has known blind spots.

> "When CPU profiling is enabled, the Go program **stops about 100 times per second** and records a sample consisting of the program counters on the currently executing goroutine's stack."

Memory profiler sampling:
> "To reduce overhead, the memory profiler only records information for **approximately one block per half megabyte allocated** (the '1-in-524288 sampling rate'), so these are **approximations** to the actual counts."

Stack-depth truncation (why a profile can under-attribute deep recursion):
> "each stack sample only includes the **bottom 100 stack frames**; during about a quarter of the samples, the recursive `main.DFS` function was more than 100 frames deeper than `main.main` so the complete trace was truncated."

`top` column semantics (so the model reads a profile correctly — flat vs cumulative):
> "The first two columns show the number of samples in which the function was running (as opposed to waiting for a called function to return)... To sort by the fourth and fifth columns, use the **`-cum`** (for cumulative) flag." `list` columns: "the number of samples taken while running that line, the number of samples taken while running that line or in code called from that line, and the line number."

Why it matters for an LLM: the model treats profile percentages as exact and reads *flat* time when it wants *cumulative* (or vice-versa). At ~100 Hz, a function that runs for <10 ms total may not appear at all; very short benchmarks produce too few samples to trust. The methodology rule: **profile long enough to accumulate samples; `-cum` to find callers, flat to find the leaf cost; the numbers are estimates with sampling error.** (Subcommand depth → `go-perf-pprof-profiling`.)

---

## 3. The USE method applied to Go services

**Source: https://www.brendangregg.com/usemethod.html** (read this session).

USE = **Utilization, Saturation, Errors**, checked **for every resource**:
> **Utilization**: "the average time that the resource was busy servicing work" (percentage over an interval).
> **Saturation**: "the degree to which the resource has extra work which it can't service, often queued" (queue length).
> **Errors**: "the count of error events."
> Central principle: **"For every resource, check utilization, saturation, and errors."**
> A resource is "all physical server functional components (CPUs, disks, busses, ...)" and can include **software resources** like "mutex locks, thread pools, and process capacity."
> Value claim: it "solves about 80% of server issues with 5% of the effort" by "directing investigation systematically rather than beginning with available metrics and working backward."

**The Go translation (the skill's contribution — map each resource to a Go diagnostic):**

| Resource | Utilization | Saturation | Errors | Go tool |
|---|---|---|---|---|
| CPU | CPU% / GOMAXPROCS busy | runnable-queue depth | — | `GODEBUG=schedtrace`, CPU profile |
| Memory | heap in-use bytes | GC frequency, swap, OOM | OOM kills | `runtime/metrics` `/gc/heap/*`, gctrace |
| Goroutine scheduler | P busy | `/sched/latencies:seconds` (runnable→running wait) | — | execution tracer, schedtrace |
| Locks (software resource) | time held | block/mutex profile contention | — | mutex/block profile |
| Channels / worker pool | workers busy | buffered queue depth, blocked sends | dropped items | tracer, block profile |
| GC | GC CPU fraction | mark-assist time, pause queue | — | `/gc/pauses:seconds`, gctrace |

Why USE matters for an LLM: the model jumps straight to "optimize the function" without asking *which resource is the bottleneck*. USE forces "is CPU saturated, or is it memory/GC, or lock contention, or scheduler latency?" *first* — and a **saturated** resource (high queue depth) is the tell that pure CPU optimization won't help. Critically: **high utilization is not the problem; saturation is.** A CPU at 100% util with zero runqueue is fine; one at 60% with a deep runqueue or lock queue is the real bottleneck — exactly the off-CPU case a CPU profile can't see (§1.2).

---

## 4. Statistical rigor — why one run lies (conceptual; commands route out)

**Source: https://pkg.go.dev/golang.org/x/perf/cmd/benchstat** (read this session). This skill owns the *why*; `go-perf-benchmarking-statistics` owns the *how*.

> "Benchstat computes statistical summaries and A/B comparisons of Go benchmarks."
> **"Each benchmark should be run at least 10 times to gather a statistically significant sample of results."**
> "By default, units use `assume=nothing`, so benchstat uses **non-parametric statistics: median for summaries, and the Mann-Whitney U-test for A/B comparisons.**"
> "By default, benchstat uses an **ɑ threshold of 0.05**, which means it is *expected* to show a difference **5% of the time even if there is no difference**."
> The `~` "means benchstat did not detect a statistically significant difference between the two inputs."
> "The p-value measures how likely it is that any differences were due to random chance (i.e., noise)."
> Geomean: "the last row shows the **geometric mean** of each column, giving an overall picture of how the benchmarks changed."

Example the skill can cite:
```
Encode/format=json-48   1.718µ ± 1%   1.423µ ± 1%  -17.20% (p=0.000 n=10)
Encode/format=gob-48    3.066µ ± 0%   3.070µ ± 2%        ~ (p=0.446 n=10)
```

The methodology principles (depth below the overview's one-line "use benchstat"):
1. **n=1 has no power.** A single `ns/op` pair cannot distinguish a real delta from CPU-frequency/GC/scheduling noise. The U-test *needs* a sample (≥10) to compute a p-value at all.
2. **`~` is a result, not a failure.** "No statistically significant difference" means *don't ship the complexity* — the change bought nothing measurable.
3. **Median, not mean.** Benchstat summarizes with the *median* because benchmark noise is one-sided (interference only ever makes a run *slower*), so the mean is skewed by outliers.
4. **Geomean for the whole suite.** When comparing many benchmarks, the geometric mean is the right aggregate (proportional changes), not an arithmetic average of percentages.
5. **α=0.05 means ~1 in 20 false positives.** Run enough benchmarks and some will show a spurious "significant" change — don't chase a lone green/red row in a large table.

---

## 5. Microbenchmarks mislead — micro vs macro

**Source: dgryski/go-perfbook (`performance.md`)** — https://github.com/dgryski/go-perfbook (read this session). The benchmark-validity points:

> "Microbenchmarks help but full system testing is best."
> "Match real-world input distributions; different data patterns provoke different algorithm behaviors" — e.g. "quicksort is O(n²) when data is sorted." "If your expected input range is <100, your benchmarks should reflect that. Using purely randomized inputs may skew behavior."
> Cache reality: "It's very easy for lookup tables to be far away in memory... making it faster to just recompute a value every time it's needed."
> Production gap: "Some issues not apparent on your laptop might be visible once deployed... hitting 250k reqs/second on a 40 core server." Garbage-collector behavior during a microbenchmark "can misrepresent real-world impact."

**Why a microbenchmark lies (the skill's checklist):**
- **Cache-hot:** the bench reuses one tiny dataset that lives in L1; production touches cold memory. The win evaporates.
- **GC-free / branch-predicted:** a tight loop with one allocation pattern lets the GC and branch predictor settle into a best case that never occurs under mixed production load.
- **Unrealistic n / distribution:** sorted vs random vs adversarial input changes the algorithm's class (quicksort example).
- **No contention:** a single-goroutine bench can't see lock contention or false sharing that only appears at GOMAXPROCS cores under load.
- **Dead-code elimination:** the compiler deletes work whose result is unused (the sink trap — mechanics owned by `go-testing-advanced`, but the *methodology warning* lives here).

Rule: a microbenchmark is a *hypothesis generator*, not proof of a production win. Confirm with a macro/system benchmark or a production profile before claiming the speedup is real.

---

## 6. The order of operations — discipline as a procedure

**Source: dgryski/go-perfbook** (read this session). The workflow, near-verbatim:

> 1. Determine performance goals; confirm you're not meeting them.
> 2. Profile to identify areas for improvement (CPU, allocations, blocking).
> 3. Benchmark using representative workloads with reproducible numbers.
> 4. Profile again to verify the issue is resolved.
> 5. Use statistical analysis tools (benchstat) to confirm improvement significance.
> 6. Verify latency numbers make sense for your use case.

Three "do we even" gates *before* touching code:
> 1. "Do we have to do this at all? **The fastest code is the code that's never run.**"
> 2. "Is this the best **algorithm**."
> 3. "Is this the best **implementation** of this algorithm."

The three-level hierarchy (where to spend effort, top-down):
> 1. **Be reasonable** — CS-101 design (algorithms, data structures).
> 2. **Be deliberate** — Go-specific implementation tweaks.
> 3. **Be dangerous** — assembly, `unsafe`, micro-opt.

**Amdahl's law as the cold-path guard** (the #4 LLM mistake): "Doubling speed in a routine consuming 5% of runtime yields only 2.5% total improvement. Focus on bottlenecks consuming 80%+ of runtime." And the macro framing: "All program tuning is either making a slow thing fast, or doing a slow thing fewer times." Plus the economics: "Algorithmic improvements... a factor of 30,000 between 1991–2008, versus compiler improvements doubling every 18 years (**Proebsting's Law**)" — i.e. algorithm/data-structure wins dwarf micro-tuning.

**Optimization is refactoring with a cost:** "rather than improving source code clarity, it improves performance... This improvement generally comes at the cost of readability." This is the exact "no profile, no readability trade" rule the overview states — restated here with the source.

Pike's Rules (**https://www.lysator.liu.se/c/pikestyle.html**, verbatim, all six — the overview only quotes 1–2):
> **1.** "You can't tell where a program is going to spend its time. Bottlenecks occur in surprising places, so don't try to second guess and put in a speed hack until you've proven that's where the bottleneck is."
> **2.** "Measure. Don't tune for speed until you've measured, and even then don't unless one part of the code overwhelms the rest."
> **3.** "Fancy algorithms are slow when n is small, and n is usually small. Fancy algorithms have big constants. Until you know that n is frequently going to be big, don't get fancy."
> **4.** "Fancy algorithms are buggier than simple ones... Use simple algorithms as well as simple data structures."
> **5.** "Data dominates. If you've chosen the right data structures and organized things well, the algorithms will almost always be self-evident."
> **6.** "There is no Rule 6."

Knuth (the canonical line the overview quotes; go-perfbook gives the full context): optimize the critical ~3%, not the noncritical 97% — paired with Herb Sutter's counterweight, "**premature pessimization**... write code that is slower than it needs to be... when equivalently complex code would be faster," so the rule is not "never think about performance," it's "don't *micro*-tune unmeasured."

---

## 7. Reproducible measurement environment

The benchmark machine is a noise source; an unpinned machine makes §4's statistics meaningless.

**perflock — https://github.com/aclements/perflock** (cloned and read `cmd/perflock/main.go` this session — exact facts):
- "Perflock is a simple locking wrapper for running benchmarks on shared hosts." It "acquire[s] a **system-wide lock** while running command."
- **Exclusive mode is the default:** "perflock prevents any other perflock'd command from running. This should be used for running benchmarks that are sensitive to the environment." → **serializes benchmarks** so two don't contend for CPU/cache simultaneously.
- `-shared` mode: "can run other shared-mode commands concurrently... for commands that would perturb benchmarks but aren't themselves benchmarks."
- **`-governor` flag, default `percent: 90`:** "set CPU frequency to `percent` between the min and max while running command, or `none` for no adjustment." It "Restore[s] the CPU governor before releasing the lock" (verified in `daemon.go`). → this is how perflock **pins clock frequency** (defeating turbo boost / thermal frequency scaling that otherwise makes the *same* code benchmark 20%+ differently run-to-run).
- Runs via a daemon (`perflock -daemon`); typical use `perflock go test -bench .`.

Other environment controls the skill should name (standard practice; commands → `go-perf-benchmarking-statistics` / `go-perf-os-tooling`):
- Pin the CPU governor to `performance`, **disable turbo boost**, disable frequency scaling — so frequency is constant.
- `taskset` / isolated CPUs (`isolcpus`) to keep the OS scheduler off the benchmark cores.
- Fix `GOMAXPROCS` explicitly (and note **Go 1.25 container-aware GOMAXPROCS** changes the default under a cgroup CPU limit — verify the floor when benchmarking in a container; routes to `go-perf-goroutines-scheduler`).
- Quiesce the machine (no browser/build in the background); prefer bare metal over a noisy-neighbor cloud VM.
- go-perfbook: benchmarks need "individual run variance... low enough to spot small improvements"; "Document benchmark steps; commit custom tooling to repository."

Why it matters for an LLM: the model claims "X is faster" from a number produced on a laptop with turbo boost and Chrome open. Without governor pinning + perflock serialization + n≥10, the delta is inside the noise floor and the U-test has nothing to bite on.

---

## 8. Tail latency & coordinated omission (methodology this skill seeds; depth → go-perf-tail-latency)

This skill should *state the principle*; `go-perf-tail-latency` owns the depth.

**Coordinated omission** (Gil Tene, ~2013 — sources below): the measuring system "inadvertently coordinates with the system being measured in a way that avoids measuring outliers." Canonical example: a load tester that **waits for the previous request to finish before sending the next** — when the system stalls for 5 s, the generator sends *nothing* during the stall, so it records "a single bad outlier that took 5 seconds" instead of the hundreds of requests that *should* have been issued and would each have shown multi-second latency. Result: "you only measure fast requests (service time)... you omit the long periods where nothing was being served because of backpressure or queuing," making a tool "catastrophically optimistic the moment the system under test starts to struggle." Fix: **intended-start-time correction** — latency is measured from when the request *should* have started, not when it actually issued; tools `wrk2` (constant-rate `-R` flag + HdrHistogram) and Vegeta do this.

Methodology rules: **report p99/p999, not the mean**; use HDR-style histograms; in Go, read `/gc/pauses:seconds` and `/sched/latencies:seconds` from `runtime/metrics`. And the dominant lever (carried from research §11): **lowering allocation rate lowers GC frequency, which is the biggest tail-latency lever — ahead of any GC knob.** Go STW pauses are sub-millisecond, so they rarely dominate the tail.

---

## 9. CI performance-regression gating & performance budgets

No single canonical primary source; this is assembled from benchstat semantics (§4) + go-perfbook ("Profile regularly in production; re-optimize as traffic changes"). The skill should teach the *philosophy*:

- **A regression that isn't gated lands silently** (LLM mistake #5). Wire a benchmark job that runs the suite `-count≥10` on `main` vs the PR, pipes both to `benchstat`, and **fails the build when a tracked benchmark regresses past a threshold** (e.g. geomean or a specific bench worse by >X% with p<0.05). Use the U-test, not eyeballing.
- **Performance budgets** are explicit limits set *from goals* ("p99 < 50 ms," "0 allocs/op on the hot encode path," "<N ns/op for the parser"). go-perfbook: "Determine performance goals; confirm you're not meeting them" — the budget is that goal made executable. A budget converts "is this fast enough?" from opinion into a CI assertion.
- **Gate allocations, not just time.** `allocs/op` is far less noisy than `ns/op` (it's deterministic per code path), so an alloc-count budget (`ReportAllocs`) is the cheapest, most reliable CI gate — a jump from 1→3 allocs/op is a real regression even when timing is noisy.
- **The CI machine is shared and noisy** (§7) — so absolute `ns/op` thresholds are fragile; prefer *relative* A/B (PR vs base on the same runner, same job) over an absolute floor, and treat `~` as "no regression."
- Re-run/refresh as the code drifts (ties to PGO profile refresh and "re-optimize as traffic changes").

---

## 10. Version facts that matter (verify, don't trust memory)

| Fact | Version | Note / source |
|---|---|---|
| `benchstat` ≥10 runs, Mann-Whitney U, α=0.05, median+geomean | current `x/perf` | pkg.go.dev/golang.org/x/perf/cmd/benchstat (read this session) |
| CPU profiler samples "~100 times per second" | stable | go.dev/blog/pprof (read this session) |
| Memory profiler "1-in-524288" (½ MB) sampling | stable | go.dev/blog/pprof |
| block/mutex profiles **OFF by default** (need `SetBlockProfileRate` / `SetMutexProfileFraction`) | stable | go.dev/doc/diagnostics |
| `for b.Loop()` benchmark loop | **1.24** | mechanics owned by go-testing-advanced |
| Container-aware GOMAXPROCS (affects benchmark env) | **1.25** | overview cites go.dev/doc/go1.25; verify cgroup floor when benching in containers |
| Green Tea GC default (changes GC baseline → re-baseline benchmarks after upgrade) | **1.26** (experiment in 1.25) | go.dev/blog/greenteagc — go-perfbook: "Benchmark after Go version upgrades" |
| PGO improves perf "around 2–14%" (modest, free) | GA 1.21 | overview cites go.dev/doc/pgo |
| perflock `-governor` default 90%, exclusive lock default | current | cloned aclements/perflock `cmd/perflock/main.go` this session |

`[VERIFY at draft time]`: exact Go 1.26 GA date; whether Green Tea is default-on in the shipped 1.26 (research says default 1.26, experiment 1.25) — re-confirm against go.dev/doc/go1.26 before asserting.

---

## 11. High-value LLM mistakes this skill corrects (≥5, with the fix)

1. **Optimizing with no profile at all** ("this loop looks slow, let me rewrite it"). Fix: Pike Rule 1 — "bottlenecks occur in surprising places"; profile/benchmark first, and check Amdahl (a 2× win on 5% of runtime = 2.5% total).
2. **Wrong diagnostic — CPU profile for a latency/scheduling/blocking problem.** A CPU profile is *blind to off-CPU waits*. Fix: latency/"slow sometimes"/blocking → execution tracer + block/mutex profile; the diagnostics page literally says the tracer (not pprof) is for "poorly parallelized execution" and pprof is "not great" for what the tracer does.
3. **Trusting one benchmark run as proof.** Fix: n≥10 + benchstat; a single `ns/op` pair has no statistical power and `~` (no significant difference) is a valid, complexity-rejecting result. α=0.05 means ~1/20 false positives in a big table.
4. **Optimizing a cold path for a big % win that moves nothing.** Fix: Amdahl / "focus on bottlenecks consuming 80%+"; the fastest code is the code never run — first ask "do we have to do this at all?"
5. **No CI gate, so regressions land silently.** Fix: gated benchstat A/B (PR vs base, same runner) failing on p<0.05 regression; gate `allocs/op` (deterministic) as the cheap reliable signal; set explicit perf budgets from goals.
6. **"Fast in a microbenchmark" ≠ fast in production.** Fix: a microbenchmark is cache-hot, GC-quiet, single-goroutine, unrealistically-distributed; confirm with a macro/system bench or a production profile (go-perfbook: "full system testing is best").
7. **Running multiple diagnostics at once and trusting all of them.** Fix: "Use tools in isolation" — precise memory profiling skews CPU profiles; block profiling perturbs the scheduler trace.
8. **Benchmarking on an unpinned machine** (turbo boost, noisy neighbors, no perflock). Fix: perflock (serialize + `-governor` clock pin), `performance` governor, disabled turbo, fixed GOMAXPROCS — otherwise the run-to-run variance buries any real delta.
9. **Coordinated omission in the load test** (generator waits for the prior request, so it skips sending during a stall and under-reports the tail). Fix: constant-rate generation + intended-start-time correction (wrk2 `-R`, HdrHistogram); report p99/p999, not the mean.
10. **Tuning GC knobs (GOGC/GOMEMLIMIT) before confirming GC is the bottleneck.** Fix: USE the resources first; the dominant GC/tail lever is usually *reducing allocation rate*, not a knob (routes to go-perf-gc-tuning / go-perf-tail-latency).

---

## 12. Primary sources (all read this session unless noted)

- **Go Diagnostics** — https://go.dev/doc/diagnostics — the 4-category taxonomy, predefined profiles (block/mutex OFF by default), "use tools in isolation," tracer-vs-profiler boundary. *Read in full.*
- **Profiling Go Programs** — https://go.dev/blog/pprof — sampling: "~100 times per second," "1-in-524288," 100-frame truncation, top/list/`-cum` column semantics. *Read.*
- **Brendan Gregg, The USE Method** — https://www.brendangregg.com/usemethod.html — Utilization/Saturation/Errors per resource; software resources (locks, pools); "80% of issues with 5% of effort." *Read.*
- **benchstat** — https://pkg.go.dev/golang.org/x/perf/cmd/benchstat — ≥10 runs, Mann-Whitney U, median, geomean, α=0.05, `~` meaning, p-value example. *Read.*
- **dgryski/go-perfbook** (`performance.md`) — https://github.com/dgryski/go-perfbook — three "do we even" gates, 6-step workflow, three-level hierarchy, Amdahl, Proebsting's Law, representative-workload / microbenchmark-lies guidance, "optimization is refactoring at the cost of readability." *Read.*
- **Rob Pike, Notes on Programming in C** — https://www.lysator.liu.se/c/pikestyle.html — Rules 1–6 verbatim. *Read.* (Overview already quotes 1–2.)
- **Knuth**, *Structured Programming with go to Statements* (1974) — premature-optimization quote (via overview + go-perfbook context). Herb Sutter's "premature pessimization" counterweight (via go-perfbook).
- **aclements/perflock** — https://github.com/aclements/perflock — exclusive lock (default, serializes benchmarks), `-governor` default 90% clock pin, restores governor on release. *Cloned and read `cmd/perflock/main.go` + `daemon.go` this session.*
- **Coordinated omission** (Gil Tene) — concept + fix. Secondary reads this session: https://www.scylladb.com/2021/04/22/on-coordinated-omission/ , https://idle-ti.me/blog/coordinated-omission/ , https://github.com/giltene/wrk2 . Primary talk to cite in the skill: Gil Tene, "How NOT to Measure Latency" — https://www.youtube.com/watch?v=lJ8ydIuPFeU (per research §11; not re-watched this session — `[VERIFY]` URL).
- **Cross-references (do not re-derive):** `go-performance/SKILL.md` (the overview this defers to); research report §0, §11, §12; plan report §2.
