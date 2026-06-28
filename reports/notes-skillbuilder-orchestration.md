# Skillbuilder orchestration notes — performant-golang

## Goal
Build MANY deep Go performance skills (`go-perf-*`) — the deep layer beneath the existing
`go-performance` overview in ../golang-skills-plugin. User directive: "many many skills."

## Plan: 1 foundation + 29 leaves = 30 skills total
Plan file: reports/skill-plan-performant-go.md (per-skill specs)
Research: reports/skill-research-performant-go.md

## Conventions established
- Skills live at: plugins/performant-golang/skills/<name>/{SKILL.md, references/common-mistakes.md, references/sources.yaml}
- Frontmatter: name / description (3rd-person auto-invoke) / allowed-tools: Read, Glob, Grep / compatibility: "Claude Code, Codex CLI, Gemini CLI"
- Reference template = go-perf-methodology/SKILL.md (the foundation, ~201 lines, dense, every claim cited)
- Agents write files only; ORCHESTRATOR commits per batch (avoids git index.lock collisions)
- git add -A is BLOCKED by a ward hook — must add explicit paths
- Commit trailer: Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>

## Progress
- [x] Phase 1 research (363 lines)
- [x] Phase 2 plan (30 skills, build order)
- [x] Scaffold committed (marketplace.json, plugin.json) — commit 24c5a2f
- [x] Foundation go-perf-methodology — commit 4931345
- [x] Batch A (bench-stats, pprof, block-mutex, execution-tracer) — commit b00e9a4
- [~] Batch B (escape-analysis, inlining, bounds-check-elimination, compiler-intrinsics) — WRITTEN, verifying

## OPEN ISSUES / observations
- go-perf-inlining agent reported writing to WRONG PATH: `...\performant-golang-skills-plugin\skills\go-perf-inlining\`
  (top-level skills/) instead of `plugins/performant-golang/skills/`. MUST verify & move.
- Several descriptions running 510-683 chars (target ~450-520). House style template itself is ~1500 chars, so acceptable; audit phase will flag if needed.
- Drafters discovered real Go 1.26 facts: new `goroutineleak` pprof profile (src/runtime/pprof/pprof.go);
  inlineMaxBudget=80, inlineExtraCallCost=57, inlineHotMaxBudget=2000 (inl.go); defer STILL blocks inlining (folklore correction).
- Some snippets use semicolon one-liners (house style) that gofmt would expand — content valid.

## Progress (continued)
- [x] Batch C (allocator-internals, sync-pool, gc-tuning, tail-latency) — commit e0f17d4
- [~] Batch D+E (struct-layout, false-sharing, data-oriented-layout, slices, maps, strings-bytes-zerocopy, encoding-json) — WRITTEN, verifying. 21/30 skills.

## Progress: ALL 30 SKILLS DRAFTED
- [~] Batch F+G (goroutines-scheduler, atomics-vs-locks, contention-and-sharding, worker-pools-throughput, pgo, simd, buffered-io, zerocopy-and-syscalls, godebug-and-metrics, os-tooling) — WRITTEN, verifying. 30/30.
- Next: commit, then Phase 4 audit + coverage dimensions.

## WAVE 2 (human-experience / process gaps) — 4 skills, ALL COMPLETE → 34 total
- go-perf-production-incidents (190L) — on-call live-incident runbook (OOM/GC-spiral/p99-cliff/goroutine-leak/CPU)
- go-perf-code-review (185L) — reviewing for perf: dual-axis (pessimization vs premature-opt), what to flag/not
- go-perf-budgets-and-lifecycle (183L) — when in cycle, budgets, CI regression as practice, re-baseline. COMPLETE despite agent's report dying on spend-limit (files verified: 10 sections, refs 230+67).
- go-perf-audience-and-tradeoffs (183L) — library-author vs app-dev vs SRE vs next-reader; clarity/speed through-line
- Minor: audience-and-tradeoffs couldn't cross-link production-incidents (parallel race; routed to real skills instead). Acceptable.
- Spend limit hit mid-wave-2 but all 4 files complete on disk. "restart incomplete" → nothing actually incomplete.
- TODO finalize: commit wave 2, update marketplace plugin description (now 34 skills), final report.

## PHASE 4 AUDIT DONE — 21 PASS / 8 WARN / 1 FAIL. Report: reports/skill-audit-performant-go.md
Fixes applied (post-audit):
- FIXED FAIL: go-perf-inlining — numbered sections 1-9, moved Routing to end as "## 8. Routing to Related Skills",
  added "## 9. Reference Files" with ${CLAUDE_SKILL_DIR} paths (was relative refs/non-portable).
- FIXED contradiction: /gc/pauses:seconds (deprecated) → /sched/pauses/total/gc:seconds in methodology SKILL (lines 71,144),
  gc-tuning SKILL (124), methodology common-mistakes (203), gc-tuning common-mistakes sample (137).
- FIXED nit: zerocopy "## 6. Routing" → "## 6. Routing to Related Skills".
- Known issue (b) bufio panic: RESOLVED — no skill claims panic; buffered-io correctly says ErrTooLong.
- No dangling routes. Version facts fully consistent across all 30.
- WARNs left as-is (acceptable, house style): 6 long descriptions (methodology 1085, bench-stats 1036, etc.);
  two sources.yaml schemas (sections_used vs supports) — both valid; overlap clusters are intentional cross-refs.
Next: commit audit + fixes, coverage-dimensions assessment, final report.

## MORE source-verified corrections to fold in during audit
- buffered-io: bufio.Scanner does NOT panic on long token — returns false + Err()==ErrTooLong (silent truncation). Plan/research §9 said "panic" — WRONG, corrected in skill.
- godebug-and-metrics: `allocfreetrace` GODEBUG REMOVED in modern runtime (not in 1.26 extern.go). `/gc/pauses:seconds` deprecated → `/sched/pauses/total/gc:seconds`. ReadMemStats STWs (confirmed mstats.go).
- simd: package is `simd/archsimd` (renamed from `simd`, issue #76473), GOEXPERIMENT=simd, 1.26, amd64-only, API unstable. Constructor names flagged [VERIFY].
- pgo: GA Go 1.21. zerocopy: io.Copy→sendfile only if dst is concrete *net.TCPConn (bufio wrapping DEFEATS it) — strong teaching point.
- os-tooling: asyncpreemptoff-as-perf-workaround is folklore, flagged [VERIFY].
- atomics: RWMutex scales poorly (issue #17973, 8x degradation cache contention).
- Description lengths: many 520-790 chars (target ~470-530). House style template is ~1500, so acceptable; audit will judge. atomics-vs-locks (786) and simd (595), pgo (581) are the longest — candidates for trim if audit flags.

## NEW source-verified facts / corrections to fold in during audit
- tail-latency: `/gc/pauses:seconds` is DEPRECATED → use `/sched/pauses/total/gc:seconds`. methodology §8 still cites old name — AUDIT FIX candidate.
- maps: never-shrink confirmed (issue #20135, TODO in map.go Clear). Swiss Tables default 1.24, up to 60% faster microbench.
- slices: real growslice — 2x under cap 256, then `newcap += (newcap+768)>>2` (~1.25x) + roundupsize. Measured 19→1 allocs w/ prealloc.
- struct-layout: measured 40→24B reorder; fieldalignment -fix works.
- false-sharing: CacheLinePadSize varies by arch (amd64=64, arm64/ppc64=128, s390x=256). Real runtime pads quoted.
- sync-pool: victim cache survives exactly one GC (pool.go poolCleanup); stdlib caps buffer at 64KB before Put (fmt/print.go, log.go, issue #23199).
- json/v2: opt-in experiment GOEXPERIMENT=jsonv2 (1.25), NOT default. Decode up to 10x, Marshal ~parity.
- size-class table moved to src/internal/runtime/gc/sizeclasses.go (68 classes, MaxSmallSize 32768).
- Several descriptions 515-560 chars (target ~520). Acceptable vs house style; audit may trim.
