# Skill Audit — performant-golang (30 go-perf-* skills)

Methodology: skill-audit (Gauntlet Phase 4, analyst role — find problems, not approve).
Target: `plugins/performant-golang/skills/` (30 skills). Domain: performant/fast Go.
Date: 2026-06-26. Auditor: analyst subagent.

---

## Executive Summary

- **Skills audited:** 30
- **PASS:** 21
- **WARN:** 8
- **FAIL:** 1 (`go-perf-inlining` — structural + cross-tool-compat deviation from the house template)

**Headline findings**

1. **One structural FAIL: `go-perf-inlining`.** It does not follow the template: sections are *unnumbered*, there is **no "Reference Files" section header**, the routing section is "## Routing" (not "Routing to Related Skills"), and — the load-bearing problem — it references its reference files with **relative paths** (`references/common-mistakes.md`) instead of `${CLAUDE_SKILL_DIR}/references/...`. That is the cross-tool-compatibility convention every other skill follows; inlining is the only one missing it.
2. **Known issue (a) CONFIRMED.** `go-perf-methodology` presents the **deprecated** metric `/gc/pauses:seconds` as current in two places (§3 USE table line 71, §8 line 144), and `go-perf-gc-tuning` lists it for monitoring (line 124) — while `go-perf-tail-latency` and `go-perf-godebug-and-metrics` correctly document it as deprecated in favor of the identical `/sched/pauses/total/gc:seconds`. Real cross-skill contradiction; fix methodology + gc-tuning.
3. **Known issue (b) RESOLVED correctly.** No skill claims `bufio.Scanner` "panics" on a long token. `go-perf-buffered-io` explicitly states it does **not** panic, returns `false`, and `Err()` yields `ErrTooLong`. Correct.
4. **No dangling routes.** Every routing target — all 30 `go-perf-*` siblings and every referenced `go-*` marketplace skill — exists on disk.
5. **Version facts are fully consistent** across all 30 skills (Green Tea, GOMAXPROCS, Swiss Tables, json/v2, PGO, simd). No contradictions.
6. **Six descriptions exceed ~600 chars** (soft WARN, the house template itself is long).
7. **Two `sources.yaml` schemas coexist** (`sections_used` vs `supports`) — both carry real URLs, accessed dates, and per-claim provenance, so no content gap, but it is an inconsistency worth normalizing.

---

## Per-Skill Table

| Skill | Frontmatter | Length | Structure | Refs | Verdict |
|---|---|---|---|---|---|
| go-perf-allocator-internals | OK | 225 | OK | OK | PASS |
| go-perf-atomics-vs-locks | OK (desc 786) | 180 | OK | OK | WARN (desc) |
| go-perf-benchmarking-statistics | OK (desc 1036) | 186 | OK | OK | WARN (desc) |
| go-perf-block-mutex-profiles | OK (desc 683) | 179 | OK | OK | WARN (desc) |
| go-perf-bounds-check-elimination | OK | 228 | OK | OK | PASS |
| go-perf-buffered-io | OK | 179 | OK | OK (supports schema) | PASS |
| go-perf-compiler-intrinsics | OK | 213 | OK | OK | PASS |
| go-perf-contention-and-sharding | OK | 211 | OK | OK | PASS |
| go-perf-data-oriented-layout | OK | 196 | OK | OK | PASS |
| go-perf-encoding-json | OK | 199 | OK | OK | PASS |
| go-perf-escape-analysis | OK | 219 | OK | OK (supports schema) | PASS |
| go-perf-execution-tracer | OK (desc 888) | 221 | OK | OK | WARN (desc) |
| go-perf-false-sharing | OK | 238 | OK | OK (supports schema) | PASS |
| go-perf-gc-tuning | OK | 217 | OK | OK | WARN (uncaveated `/gc/pauses:seconds`) |
| go-perf-godebug-and-metrics | OK | 208 | OK | OK | PASS |
| go-perf-goroutines-scheduler | OK | 183 | OK | OK | PASS |
| **go-perf-inlining** | OK (desc 526) | 183 | **FAIL** (unnumbered; no Reference Files header; "## Routing") | **relative paths, no `${CLAUDE_SKILL_DIR}`** | **FAIL** |
| go-perf-maps | OK | 238 | OK | OK | PASS |
| go-perf-methodology | OK (desc 1085) | 201 | OK | OK | WARN (desc + deprecated metric) |
| go-perf-os-tooling | OK | 173 | OK | OK | PASS |
| go-perf-pgo | OK | 179 | OK | OK (supports schema) | PASS |
| go-perf-pprof-profiling | OK (desc 636) | 194 | OK | OK (supports schema) | WARN (desc) |
| go-perf-simd | OK | 176 | OK | OK (supports schema) | PASS |
| go-perf-slices | OK | 189 | OK | OK (supports schema) | PASS |
| go-perf-strings-bytes-zerocopy | OK | 181 | OK | OK | PASS |
| go-perf-struct-layout | OK | 179 | OK | OK | PASS |
| go-perf-sync-pool | OK | 186 | OK | OK | PASS |
| go-perf-tail-latency | OK | 237 | OK | OK | PASS |
| go-perf-worker-pools-throughput | OK | 190 | OK | OK | PASS |
| go-perf-zerocopy-and-syscalls | OK | 231 | header "## 6. Routing" (not "Routing to Related Skills") | OK (supports schema) | WARN (routing header) |

All 30: `name` matches directory; `allowed-tools: Read, Glob, Grep`; `compatibility: "Claude Code, Codex CLI, Gemini CLI"`; descriptions are third-person with explicit auto-invoke triggers ("Fires on…"/"Auto-invokes…"). Line counts all fall within 173–238 (inside the 165–240 target).

---

## Dangling Routes

**None.**

- All 30 `go-perf-*` routing tokens resolve to directories in this plugin.
- Every `go-*` marketplace target referenced resolves under `C:\Users\Q\code\golang-skills-plugin\plugins\golang\skills\`: `go-performance`, `go-sync-primitives`, `go-version-feature-map`, `go-slices-and-maps`, `go-concurrency-goroutines`, `go-race-and-memory-model`, `go-strings-bytes-runes`, `go-testing-advanced`, `go-json`, `go-channels-select`, `go-naming-and-style`, `go-context`, `go-idiomatic-discipline`, `go-zero-values-and-construction`, `go-slog-logging`, `go-error-handling`. (The last four were not in the prompt's example list but all exist on disk — verified.)

---

## Version-Fact Consistency

All shared version facts agree across every skill that states them. No contradictions found.

| Fact | Stated as | Skills carrying it | Consistent? |
|---|---|---|---|
| Green Tea GC | 1.25 experiment (`GOEXPERIMENT=greenteagc`), default 1.26 | gc-tuning, methodology, godebug-and-metrics, tail-latency | YES |
| Container-aware GOMAXPROCS | Go 1.25 (cgroup CPU limit; `containermaxprocs`) | methodology, benchmarking-statistics, contention-and-sharding, execution-tracer, godebug-and-metrics, goroutines-scheduler | YES |
| Swiss Tables maps | default since Go 1.24 (`GOEXPERIMENT=noswissmap` to A/B) | maps, contention-and-sharding | YES |
| json/v2 + jsontext | Go 1.25 experiment (`GOEXPERIMENT=jsonv2`) | encoding-json, strings-bytes-zerocopy | YES |
| PGO GA | Go 1.21 (`-pgo=auto` default) | pgo, compiler-intrinsics | YES |
| simd / `simd/archsimd` | Go 1.26 experimental, `GOEXPERIMENT=simd`, amd64-only | simd, data-oriented-layout | YES |

Nice catch already baked in: `go-perf-simd` uses the correct **renamed** import path `simd/archsimd` (not the old `simd`) and explicitly notes the rename.

---

## Known-Issue Checks

**(a) `/gc/pauses:seconds` deprecation — CONFIRMED INCONSISTENCY.**
- `go-perf-godebug-and-metrics` (line 131, line 190, common-mistakes.md §2) and `go-perf-tail-latency` (line 89, line 208) correctly state it is **deprecated**, "Prefer the identical `/sched/pauses/total/gc:seconds`."
- BUT `go-perf-methodology` presents it as the current GC-saturation metric in the §3 USE table (line 71) and again in §8 (line 144: "read `/gc/pauses:seconds` and `/sched/latencies:seconds`") with no deprecation note.
- AND `go-perf-gc-tuning` (line 124) lists `/gc/pauses:seconds` among the metrics to "prefer for monitoring," also without the caveat.
- This is a genuine cross-skill contradiction on a shared fact. The two leaf skills are right; the methodology and gc-tuning skills are stale.

**(b) `bufio.Scanner` "panics" — RESOLVED CORRECTLY.**
- No skill claims a panic. `go-perf-buffered-io` (line 91, line 146, common-mistakes.md line 69) explicitly says it does **not** panic: `Scan` returns `false`, `Err()` returns `ErrTooLong` (`"bufio.Scanner: token too long"`), with the correctness consequence (silent truncated-prefix processing if `Err()` is ignored) spelled out and cited. Correct and well-handled.

---

## Overlap / Duplication

No two skills are redundant, but several clusters share scope and rely on cross-references to stay distinct. Watch these pairs for boundary drift:

- **`go-perf-false-sharing` ↔ `go-perf-contention-and-sharding` ↔ `go-perf-atomics-vs-locks`** — the concurrency-contention cluster. Cache-line padding, shard counts, and atomic-vs-mutex all touch "reduce contention." They route to each other; boundaries currently read as intentional (false-sharing = cache lines, contention-and-sharding = shard design, atomics-vs-locks = primitive choice), but this is the densest overlap zone.
- **`go-perf-struct-layout` ↔ `go-perf-data-oriented-layout`** — field ordering/padding vs SoA/AoS and access patterns. Adjacent; cross-referenced. Keep struct-layout at the single-struct level and data-oriented at the collection level.
- **`go-perf-strings-bytes-zerocopy` ↔ `go-perf-zerocopy-and-syscalls`** — both carry "zerocopy" in the name. Different domains (string/[]byte conversion vs `splice`/`mmap`/`writev` syscalls), but the shared keyword is an **auto-invoke collision risk**: a query like "zero copy in Go" could match either description. Consider tightening triggers.
- **`go-perf-maps` ↔ sibling `go-slices-and-maps`** — intentional perf-vs-correctness split, correctly routed. Not a problem, noted for completeness.

---

## sources.yaml Schema Inconsistency (global WARN)

Two provenance schemas are in use, both valid:
- **`sections_used` schema** (template/methodology style): 21 skills. Keys: `name`, `url`, `type`, `accessed`, `sections_used`.
- **`supports` schema** (pprof style): 9 skills — buffered-io, escape-analysis, false-sharing, inlining, pgo, pprof-profiling, simd, slices, zerocopy-and-syscalls. Keys: `id`, `title`, `publisher`, `url`, `accessed`, `supports`.

Every `sources.yaml` (all 30) has real URLs and `accessed: "2026-06-26"` dates and a per-claim provenance list. No fabricated-looking entries spotted; citations in SKILL bodies are inline-linked throughout. The only issue is the divided convention — any downstream tooling that parses `sections_used` will silently miss provenance in the 9 `supports`-schema files.

---

## Prioritized Recommended Fixes

**P1 — structural FAIL, must fix before ship**
1. **`go-perf-inlining/SKILL.md`** — bring it onto the house template:
   - Number the sections (`## 1.`, `## 2.`, …).
   - Rename "## Routing" → "## N. Routing to Related Skills".
   - Add a "## N. Reference Files" section.
   - Replace the trailing relative `See `references/common-mistakes.md` … `references/sources.yaml`` with the `${CLAUDE_SKILL_DIR}/references/...` form every other skill uses. **This is the cross-tool-compatibility fix** — relative paths are the one concrete portability defect in the set.

**P2 — factual contradiction (known issue a)**
2. **`go-perf-methodology/SKILL.md`** lines 71 and 144 — switch `/gc/pauses:seconds` to `/sched/pauses/total/gc:seconds`, or annotate it as deprecated, to match tail-latency and godebug-and-metrics.
3. **`go-perf-gc-tuning/SKILL.md`** line 124 — same: stop recommending the deprecated `/gc/pauses:seconds` for monitoring without the caveat.

**P3 — consistency / polish (WARN)**
4. **`go-perf-zerocopy-and-syscalls/SKILL.md`** — rename "## 6. Routing" to "Routing to Related Skills" to match the other 28.
5. **Normalize `sources.yaml` schema** — pick one of `sections_used` / `supports` and convert the 9 outliers (or the 21) so downstream parsers see uniform provenance.
6. **Long descriptions (soft):** methodology (1085), benchmarking-statistics (1036), execution-tracer (888), atomics-vs-locks (786), block-mutex-profiles (683), pprof-profiling (636) exceed ~600 chars. Trim if a target tool surface truncates; otherwise acceptable given the house style.
7. **Auto-invoke collision:** tighten triggers on `go-perf-strings-bytes-zerocopy` vs `go-perf-zerocopy-and-syscalls` so a bare "zero copy" query routes deterministically.

---

## What is solid (no action)

- Routing graph is complete — zero dangling targets.
- Version facts fully consistent — the multi-agent build did not fork on Green Tea / GOMAXPROCS / Swiss / json-v2 / PGO / simd.
- All 30 reference dirs present with non-empty `common-mistakes.md` (wrong/right contrasts) and `sources.yaml` (dated, real URLs).
- Frontmatter valid on all 30; names match directories; tool and compat fields uniform.
- Known issue (b) handled correctly.
