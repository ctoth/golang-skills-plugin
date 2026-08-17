# Production-incident anti-patterns in LLM-generated Go on-call work
## Contents

- [1. Restarting the pod before capturing any evidence](#1-restarting-the-pod-before-capturing-any-evidence)
- [2. "Just bump the memory limit" on an OOMKill without finding the leak](#2-just-bump-the-memory-limit-on-an-oomkill-without-finding-the-leak)
- [3. Running with no GOMEMLIMIT in a fixed-memory container](#3-running-with-no-gomemlimit-in-a-fixed-memory-container)
- [4. Setting a GOMEMLIMIT you can't honor — trading an OOM for a death-spiral](#4-setting-a-gomemlimit-you-cant-honor-trading-an-oom-for-a-death-spiral)
- [5. Reaching for a CPU profile to explain a p99 latency cliff](#5-reaching-for-a-cpu-profile-to-explain-a-p99-latency-cliff)
- [6. Trying to enable the tracer only after the spike happens](#6-trying-to-enable-the-tracer-only-after-the-spike-happens)
- [7. A goroutine leak misdiagnosed as a memory leak — patched with a bigger limit](#7-a-goroutine-leak-misdiagnosed-as-a-memory-leak-patched-with-a-bigger-limit)
- [8. Exposing /debug/pprof/ on the public, user-facing port](#8-exposing-debugpprof-on-the-public-user-facing-port)
- [9. Taking a CPU profile and a memory profile at the same time on the sick box](#9-taking-a-cpu-profile-and-a-memory-profile-at-the-same-time-on-the-sick-box)
- [10. Jumping straight to a root-cause theory instead of stabilizing first](#10-jumping-straight-to-a-root-cause-theory-instead-of-stabilizing-first)


Each entry is a thing models (and tired humans) do during a live Go performance
incident, the corrected move, and the source that grounds it.

---

## 1. Restarting the pod before capturing any evidence

**Wrong:** "The pod is OOMKilled — `kubectl delete pod` to recover, then watch."
The restart clears the symptom and destroys the heap profile, goroutine dump, and
in-memory trace. The incident recurs next week with no new data.

**Right:** Stabilize *and preserve the evidence* — "Stop the bleeding, restore
service, and **preserve the evidence for root-causing**"
([Managing Incidents](https://sre.google/sre-book/managing-incidents/)). Pull
`/debug/pprof/heap` and `/debug/pprof/goroutine` off the sick instance first, or
cordon one sick replica for forensics before killing the rest. Capture, *then*
restart.

---

## 2. "Just bump the memory limit" on an OOMKill without finding the leak

**Wrong:** Pod OOMs → raise the container memory limit / `GOMEMLIMIT` and move on.

**Right:** Read the dashboard *shape* first. A **monotonic** RSS climb that never
recovers is a leak (Go code holding references the GC can't free, often leaked
goroutines); a bigger limit only lengthens the fuse before the identical OOMKill,
and you've discarded the heap profile that names the culprit. Capture the
`inuse_space` heap profile — pprof defaults to "`-inuse_space` (live objects,
scaled by size)" ([runtime/pprof](https://pkg.go.dev/runtime/pprof)) — and fix the
allocation site. Raise the limit only after confirming a **sawtooth** (real
working set), not a leak.

---

## 3. Running with no `GOMEMLIMIT` in a fixed-memory container

**Wrong:** Deploy to a 1 GiB container with only `GOGC=100` set; the runtime GCs on
growth ratio alone, sails past the container limit, and gets OOMKilled.

**Right:** Set a soft `GOMEMLIMIT` below the container limit so the GC fights to
stay under the ceiling instead of OOMing — "leave an additional 5-10% of headroom
to account for memory sources the Go runtime is unaware of"
([GC Guide](https://go.dev/doc/gc-guide)). This is the right pattern *when the Go
program is the only thing in the container*, "a good example is the deployment of a
web service into containers with a fixed amount of available memory"
([GC Guide](https://go.dev/doc/gc-guide)).

---

## 4. Setting a `GOMEMLIMIT` you can't honor — trading an OOM for a death-spiral

**Wrong:** To "be safe," set `GOMEMLIMIT` far below the live working set. The GC now
runs back-to-back trying to maintain an impossible target; CPU pegs in GC,
throughput collapses.

**Right:** Recognize thrashing — "the program fails to make reasonable progress due
to constant GC cycles ... it effectively stalls the program" — and relax the limit,
because "in many cases, an indefinite stall is worse than an out-of-memory
condition, which tends to result in a much faster failure"
([GC Guide](https://go.dev/doc/gc-guide)). Set the limit at the real working set
plus headroom; cut allocation rate for the durable fix.

---

## 5. Reaching for a CPU profile to explain a p99 latency cliff

**Wrong:** "Latency spiked — take a CPU profile and find the hot function."
A request slow because it's blocked on a lock, channel, syscall, or GC mark-assist
spends **no** CPU and never shows up.

**Right:** A CPU profile "determines where a program spends its time while actively
consuming CPU cycles (as opposed to while sleeping or waiting for I/O)"
([Diagnostics](https://go.dev/doc/diagnostics)) — it is blind to off-CPU time. For
a rare tail spike use the Go 1.25 flight recorder, which captures the trace window
*after* the spike: "the power of hindsight ... capture just what went wrong, after
it's already happened" ([Flight Recorder](https://go.dev/blog/flight-recorder)).

---

## 6. Trying to enable the tracer only after the spike happens

**Wrong:** On a latency alert, SSH in and call `trace.Start` to catch the next spike.
Rare spikes are unpredictable; "by the time it happens it's already too late to call
`Start`!" ([Flight Recorder](https://go.dev/blog/flight-recorder)).

**Right:** Run the flight recorder *continuously* with a bounded ring buffer
(`MinAge`, `MaxBytes`) and snapshot only on a slow request:
`if fr.Enabled() && time.Since(start) > 100*time.Millisecond { go captureSnapshot(fr) }`
([Flight Recorder](https://go.dev/blog/flight-recorder)). The buffer already holds
the seconds leading up to the spike.

---

## 7. A goroutine leak misdiagnosed as a memory leak — patched with a bigger limit

**Wrong:** Memory climbs monotonically → assume allocation churn → raise the limit.
But the heap profile is modest; the memory is in goroutine stacks.

**Right:** Always check the goroutine profile alongside the heap on a monotonic
climb — "stack traces of all current goroutines"
([runtime/pprof](https://pkg.go.dev/runtime/pprof)). Thousands of goroutines stuck
on the **same line** (a send on a channel with no receiver, a mutex never released,
a missing `context` cancel) is a leak; each pins its stack and captured variables.
The fix is correctness, not a memory knob (→ `go-concurrency-goroutines`).

---

## 8. Exposing `/debug/pprof/` on the public, user-facing port

**Wrong:** `import _ "net/http/pprof"` and serve it on the same `http.DefaultServeMux`
that handles `:443` user traffic. It's now an unauthenticated heap/goroutine/CPU
dump of your process and a denial-of-service handle.

**Right:** Mount pprof on a **private admin listener** (localhost or internal
network only), separate from the public mux. pprof is "typically only imported for
the side effect of registering its HTTP handlers"
([net/http/pprof](https://pkg.go.dev/net/http/pprof)) — register those handlers on
a dedicated `http.ServeMux` bound to `127.0.0.1:6060`, not the internet. (Safe-
exposure depth → `go-perf-pprof-profiling`.)

---

## 9. Taking a CPU profile and a memory profile at the same time on the sick box

**Wrong:** Fire off CPU and heap profiling simultaneously to "save time" during the
incident, then trust both.

**Right:** Use diagnostics in isolation — "precise memory profiling skews CPU
profiles" ([Diagnostics](https://go.dev/doc/diagnostics)). Take the CPU profile,
let it finish, then take the heap snapshot. Concurrent profiles perturb each other
and you read two distorted pictures.

---

## 10. Jumping straight to a root-cause theory instead of stabilizing first

**Wrong:** At 3am, immediately start editing config and forming theories about the
cause while the system is still down — and latch onto last month's incident as the
cause because "it happened once, it must be happening again."

**Right:** "Your first response in a major outage may be to start troubleshooting
and try to find a root cause as quickly as possible. **Ignore that instinct!**" —
stabilize and "make the system work as well as it can under the circumstances"
first, because "stopping the bleeding should be your first priority"
([Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)).
Then capture, then diagnose. Beware that "correlation is not causation" (ibid.).
