# Common Benchmarking-Statistics Mistakes
## Contents

- [1. Declaring a winner from two single ns/op numbers](#1-declaring-a-winner-from-two-single-nsop-numbers)
- [2. Omitting -benchmem (and ignoring allocs/op)](#2-omitting--benchmem-and-ignoring-allocsop)
- [3. Leaving -run=. so the package tests run during the bench](#3-leaving--run-so-the-package-tests-run-during-the-bench)
- [4. Reading the delta but ignoring a wide ±](#4-reading-the-delta-but-ignoring-a-wide)
- [5. Chasing a lone "significant" row in a large table](#5-chasing-a-lone-significant-row-in-a-large-table)
- [6. Treating ~ as a failure to be re-run until it "passes"](#6-treating-as-a-failure-to-be-re-run-until-it-passes)
- [7. Reporting ns/op for a throughput question](#7-reporting-nsop-for-a-throughput-question)
- [8. Benchmarking on an unpinned machine](#8-benchmarking-on-an-unpinned-machine)
- [9. Running all of old, then all of new, while the machine drifts](#9-running-all-of-old-then-all-of-new-while-the-machine-drifts)
- [10. No performance-regression gate in CI, or an absolute ns/op floor](#10-no-performance-regression-gate-in-ci-or-an-absolute-nsop-floor)


Anti-patterns in LLM-generated Go benchmark *measurement* — the command-level and statistical
failures that produce a confident-but-wrong "X is faster." Each has a wrong/right contrast and a
primary-source citation. The skill (`go-perf-benchmarking-statistics`) owns the commands and
statistics; this file holds the depth. RIGHT examples build clean under `gofmt`, `go vet`, and
`go test` on Go 1.26. Benchmark *mechanics* (the `b.Loop` loop, the sink/DCE trap, `ResetTimer`,
`RunParallel`) live in `go-testing-advanced`; the *why-one-run-lies* concept lives in
`go-perf-methodology`.

---

## 1. Declaring a winner from two single `ns/op` numbers

**The problem:** The model runs each side once, sees `182 ns/op` vs `179 ns/op`, and ships. With
`-count=1` there is one data point per side, so the Mann–Whitney U-test has no power and benchstat
can only print `~`. "Each benchmark should be run at least 10 times to gather a statistically
significant sample of results" ([benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat)).

```sh
# WRONG — one run each, eyeball the difference
go test -bench=BenchmarkX            # old: 182 ns/op
go test -bench=BenchmarkX            # new: 179 ns/op   ← 3 ns of noise, not a result

# RIGHT — n≥10 each into files; let the U-test judge
go test -run='^$' -bench=BenchmarkX -benchmem -count=10 > old.txt
go test -run='^$' -bench=BenchmarkX -benchmem -count=10 > new.txt
benchstat old.txt new.txt            # prints the delta with p-value, or ~ if not significant
```

`~` is a valid, complexity-rejecting result — the change bought nothing measurable.

*Source: [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat). Depth: SKILL §1–3.*

---

## 2. Omitting `-benchmem` (and ignoring `allocs/op`)

**The problem:** The model measures only `ns/op` and misses that the "faster" version allocates three
times as much, or that the real regression is a 1→3 jump in `allocs/op`. `allocs/op` is deterministic
per code path, so it is the least-noisy signal available and the most reliable gate. `b.ReportAllocs`
(or `-benchmem`) "enables malloc statistics for this benchmark"
([testing](https://pkg.go.dev/testing#B.ReportAllocs)).

```sh
# WRONG — time only; an allocation regression is invisible
go test -bench=. -count=10 > new.txt

# RIGHT — always carry the alloc columns
go test -run='^$' -bench=. -benchmem -count=10 > new.txt
benchstat old.txt new.txt   # now B/op and allocs/op appear as their own comparison columns
```

*Source: [testing](https://pkg.go.dev/testing#B.ReportAllocs). Depth: SKILL §1, §7.*

---

## 3. Leaving `-run=.` so the package tests run during the bench

**The problem:** The model runs `go test -bench=.` without disabling tests, so every unit test in the
package executes alongside the benchmark — adding work, output, and sometimes shared global state that
skews the numbers. Disable tests with an unmatchable `-run` pattern
([Dave Cheney, How to Write Benchmarks](https://dave.cheney.net/2013/06/30/how-to-write-benchmarks-in-go)).

```sh
# WRONG — -run defaults to "." so all Test* functions run too
go test -bench=BenchmarkEncode -count=10

# RIGHT — '^$' matches no test, so only the benchmark runs
go test -run='^$' -bench=BenchmarkEncode -benchmem -count=10
```

*Source: [Dave Cheney](https://dave.cheney.net/2013/06/30/how-to-write-benchmarks-in-go). Depth: SKILL §1.*

---

## 4. Reading the delta but ignoring a wide `±`

**The problem:** The model sees `-8%` and reports a win, without noticing the confidence interval is
`± 12%`. benchstat "computes the median and the 95% confidence interval for the median"
([benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat)); a `±` above a few percent means the
*machine* is noisy (§6), so the delta is inside the spread and untrustworthy — fix the machine, don't
report the number.

```text
# WRONG — "json decode is 8% faster!"
Decode-8   1.42µ ± 11%   1.30µ ± 14%   -8.0% (p=0.21 n=10)
#   ± of 11–14% and p=0.21 → this is noise; the machine isn't pinned

# RIGHT — pin the machine, re-run, then read a tight interval
perflock -governor 90% go test -run='^$' -bench=Decode -count=10 > new.txt
Decode-8   1.42µ ± 1%    1.30µ ± 1%    -8.5% (p=0.000 n=10)   ← now trustworthy
```

*Source: [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat). Depth: SKILL §2, §6.*

---

## 5. Chasing a lone "significant" row in a large table

**The problem:** The model runs 40 benchmarks, sees one flip to a significant win, and credits its
change — ignoring that benchstat "uses an ɑ threshold of 0.05, which means it is *expected* to show a
difference 5% of the time even if there is no difference"
([benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat)). In a 40-row table ~2 false
positives are *expected* under the null.

```text
# WRONG — "BenchmarkParseDate improved 4% (p=0.03), my refactor worked!"
#   39 other rows are ~; this is the 1-in-20 the α threshold predicts

# RIGHT — judge the suite, not a lone row
#   - read the geomean row for the proportional overall picture
#   - a real win shows up coherently across related benchmarks
#   - trust an isolated row only if it is the targeted bench AND p<0.01 with a large effect
```

*Source: [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat) (α=0.05, geomean). Depth: SKILL §2.*

---

## 6. Treating `~` as a failure to be re-run until it "passes"

**The problem:** The model gets a `~` (no significant difference), assumes the benchmark is broken,
and re-runs until a `±` outlier produces a "significant" number it likes. `~` means benchstat "did not
detect a statistically significant difference" — a `p=0.446` "very likely … simply due to random
chance" ([benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat)). Re-rolling for the result
you want is p-hacking.

```text
# WRONG — "it says ~, run it again until it shows an improvement"
benchstat old.txt new.txt   # Encode/gob  3.066µ  3.070µ  ~ (p=0.446 n=10)
#   ...re-run five times, keep the run where noise made it "significant"

# RIGHT — accept ~ as the answer: the change is not measurable
#   either the optimization doesn't help, or the effect is below the noise floor.
#   Don't ship the added complexity for an unmeasurable delta.
```

*Source: [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat). Depth: SKILL §2.*

---

## 7. Reporting `ns/op` for a throughput question

**The problem:** The model compares a codec or compressor by `ns/op` alone, so a change that is slower
per call but processes a bigger batch looks like a loss when throughput actually rose. `SetBytes`
"records the number of bytes processed in a single operation. If this is called, the benchmark will
report ns/op and MB/s" ([testing](https://pkg.go.dev/testing#B.SetBytes)).

```go
// WRONG — ns/op only; throughput is invisible
func BenchmarkDecode(b *testing.B) {
	payload := loadPayload()
	for b.Loop() {
		_, _ = Decode(payload)
	}
}

// RIGHT — SetBytes makes the framework emit MB/s; ReportMetric for any other unit
func BenchmarkDecode(b *testing.B) {
	payload := loadPayload()
	b.SetBytes(int64(len(payload)))
	b.ReportAllocs()
	for b.Loop() {
		_, _ = Decode(payload)
	}
	// or, for non-byte work:
	// b.ReportMetric(float64(rows)/float64(b.N), "rows/op")
}
```

`ReportMetric` "adds 'n unit' to the reported benchmark results … by convention units should end in
'/op'" and "panics if unit … contains any whitespace"
([testing](https://pkg.go.dev/testing#B.ReportMetric)).

*Source: [testing](https://pkg.go.dev/testing#B.SetBytes), [#B.ReportMetric](https://pkg.go.dev/testing#B.ReportMetric). Depth: SKILL §5.*

---

## 8. Benchmarking on an unpinned machine

**The problem:** The model reports "X is faster" from a laptop with turbo boost on and a browser
open. Frequency scaling alone makes the *same* code vary 20%+ run-to-run, so the delta is inside the
noise floor. perflock pins both contention and clock: it takes "a system-wide lock while running
command," its exclusive default "prevents any other perflock'd command from running" (serializing
benchmarks), and `-governor` (default 90%) sets the CPU frequency "between the min and max" to defeat
turbo ([perflock](https://github.com/aclements/perflock)).

```sh
# WRONG — turbo on, noisy neighbors, n=1 → "looks 8% faster"
go test -bench=. -count=1

# RIGHT — serialize + pin the clock, then n≥10 for the U-test
perflock -governor 90% go test -run='^$' -bench=. -benchmem -count=10 > new.txt
# also: governor=performance (if not using perflock), turbo off, fixed GOMAXPROCS, taskset, quiet box
```

In a container, note Go 1.25 makes the default `GOMAXPROCS` container-aware (a cgroup CPU limit lowers
it), so verify the parallelism floor ([Go 1.25](https://go.dev/doc/go1.25)).

*Source: [perflock](https://github.com/aclements/perflock). Depth: SKILL §6.*

---

## 9. Running all of `old`, then all of `new`, while the machine drifts

**The problem:** The model runs the full old suite, then the full new suite, minutes apart. Thermals
and background load drift over those minutes, so the drift gets attributed to the *change*. The fix is
`-count` (the sample) plus a pinned machine that bounds the drift; for long suites, interleave the two
binaries.

```sh
# WRONG — old suite finishes warm, new suite runs hot → "new is 5% slower" (it's thermal drift)
go test -bench=. -count=10 > old.txt    # minute 0–3, cool
# ...change branch...
go test -bench=. -count=10 > new.txt    # minute 3–6, throttling

# RIGHT — pin the clock so thermals can't drift, and keep -count high
perflock -governor 90% go test -run='^$' -bench=. -count=10 > old.txt
perflock -governor 90% go test -run='^$' -bench=. -count=10 > new.txt
# the 90% governor holds frequency constant across both runs
```

*Source: [perflock](https://github.com/aclements/perflock); [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat). Depth: SKILL §3, §6.*

---

## 10. No performance-regression gate in CI, or an absolute `ns/op` floor

**The problem:** Either the benchmark exists but nothing runs it on PRs (regressions land silently),
or CI asserts an absolute `ns/op < N` threshold that the shared, noisy runner trips at random. The
right gate is *relative*: PR vs base on the same runner, with benchstat judging significance, and
`allocs/op` (deterministic) as the primary budget.

```sh
# WRONG — absolute floor on a shared runner, or no gate at all
go test -bench=. | awk '/ns\/op/ {if ($3 > 200) exit 1}'   # flaky: the runner's clock varies

# RIGHT — relative A/B on the same runner; gate allocs first, treat ~ as no-regression
git switch --detach origin/main
go test -run='^$' -bench=. -benchmem -count=10 > base.txt
git switch --detach "$PR_SHA"
go test -run='^$' -bench=. -benchmem -count=10 > pr.txt
benchstat base.txt pr.txt   # fail the build if a tracked bench regresses past threshold (p<0.05),
                            #   or if allocs/op rises on a budgeted hot path
```

*Source: [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat); [go-perfbook](https://github.com/dgryski/go-perfbook). Depth: SKILL §7.*
