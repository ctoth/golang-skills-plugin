# Skillbuilder: Golang — Orchestration Notes

**Goal:** Build a comprehensive set of Go agent-skills, modeled on the 12-skill
TypeScript set at `../typescript-skills-plugin` but MORE comprehensive.

## What I know
- Quality bar (from TS `typescript-type-safety-discipline/SKILL.md`): heavy primary-source
  citation inline (every factual claim links a spec/doc URL), a dual-axis "policy" spine
  skill that other skills route to, cross-references between skills, and reference files:
  `common-mistakes.md` (wrong/right code + citation per item), `sources.yaml`
  (name/url/type/accessed/sections_used), plus domain-specific references.
- Frontmatter shape: `name`, `description` (long, says what it guides + when it auto-invokes),
  `allowed-tools: Read, Glob, Grep`, `compatibility: "Claude Code, Codex CLI, Gemini CLI"`.
- Skill dir refs use `${CLAUDE_SKILL_DIR}/references/...`.
- TS set has 12 skills. Go target: "even more comprehensive" — expect ~16-22 skills.
- Go 1.26.0 installed locally (can compile/vet example code for verification).

## Layout decided
- `.claude-plugin/marketplace.json` (golang-skills-marketplace) — COMMITTED
- `plugins/golang/.claude-plugin/plugin.json` — COMMITTED
- skills go under `plugins/golang/skills/<skill-name>/SKILL.md`
- reports under `reports/`

## Pipeline state
- **Phase 1 (research):** RUNNING — researcher agent `a372b0f6bf9edad5a` (background),
  writing `reports/skill-research-golang.md`. Domain map of ~15-25 skill candidates w/ URLs.
- **Phase 2 (plan):** blocked on Phase 1. Will run skill-plan, then GATE for Q's confirmation.
- **Phase 3 (draft):** blocked on Phase 2. Foundation skill first, then batches of 2-3.
- **Phase 4 (audit):** blocked on Phase 3. skill-audit + 4 coverage dimensions.

## Phase 1 DONE
`reports/skill-research-golang.md` (739 lines) — 29 candidates, primary-source URLs,
version map through Go 1.26. Verified on disk.

## Phase 2 DONE (awaiting user gate)
`reports/skill-plan-golang.md` (417 lines). Decisions:
- **25 skills** (1 policy-root + 24). 5 merges from 29 candidates, nothing dropped.
- **Foundation = `go-idiomatic-discipline`** (POLICY-ROOT, dual-axis: floor=don't fight Go/handle
  errors honestly; ceiling=don't over-abstract; meta-rule "clear AND correct"). Built FIRST,
  quality reference for all drafters.
- Wave 0: foundation alone. Wave 1: 15 technical-core skills (5 batches). Wave 2: 9 skills
  (naming/slog, testing×2, modules/layout, tooling/perf/version-map).
- Human-Experience dimension is the thin spot — plan recommends baking a "who suffers when done
  badly" requirement into each drafter prompt rather than a separate HE skill (TS set same shape).
- 4 open questions, all with sane defaults (keep version-map standalone; testify=discouraged-not-banned;
  treat 1.26 as released; keep 5 concurrency skills).

## GATE PASSED
Q approved all 25 skills, defaults ratified (Approve all 25). Phase 3 drafting underway.

## Phase 3 — drafting
Foundation `go-idiomatic-discipline` DONE + quality-verified by me (163-line SKILL.md, mirrors TS
root exactly; gofmt-clean, go vet/build/test pass). Commit d90ff04 on master. It is the reference bar.

**Drafting protocol decided:**
- Each skill = ONE combined research+draft agent (WebFetch real sources → draft → VERIFY Go compiles → report).
- Agents do NOT git commit (avoids parallel index.lock races on Windows). I commit each skill dir
  myself after verifying files on disk. Clean history, I keep oversight.
- Each agent: reads foundation SKILL.md as bar + its plan §1 entry + research section; cites every
  claim to a fetched primary source; writes SKILL.md + references/common-mistakes.md + references/sources.yaml
  (+ domain-specific ref where useful); RIGHT Go examples must be gofmt-clean + go vet/build clean.
- Batches of 3. Build order = most-routed-to first.

**Batch plan (24 remaining):**
- B1: go-error-handling, go-defer-panic-recover, go-interfaces  ← IN FLIGHT
- B2: go-concurrency-goroutines, go-channels-select, go-context
- B3: go-sync-primitives, go-race-and-memory-model, go-generics
- B4: go-slices-and-maps, go-strings-bytes-runes, go-json
- B5: go-time, go-zero-values-and-construction, go-iterators-rangefunc
- B6: go-naming-and-style, go-slog-logging, go-testing-tabledriven
- B7: go-testing-advanced, go-modules-and-versioning, go-project-layout
- B8: go-tooling-and-static-analysis, go-performance, go-version-feature-map

Note: committed on `master` (repo's current branch). main = nominal PR branch. Decide at end.

## Progress log
- Foundation go-idiomatic-discipline: DONE, committed d90ff04. (163 lines)
- B1 DONE + committed: go-error-handling (3a44b1c, 216L), go-defer-panic-recover (83fcfaf, 193L),
  go-interfaces (60c8230, 229L). All gofmt-clean, vet/build/test pass. Typed-nil gotcha proven by test.
- B2 DONE (verified green, NOT yet committed): go-concurrency-goroutines (259L, real errgroup compiled,
  5 tests pass), go-channels-select (263L, tests pass incl -race, send-on-closed proven via recover),
  go-context (220L, vet lostcancel proven to fire on WRONG + clean on RIGHT). → COMMIT NEXT.
- Note: 2 skills over the ~230 target (259/263) — agents justified: more distinct mechanics. ACCEPTED
  (comprehensiveness is the explicit goal); audit can trim if needed.
- Diagnostics noise = gopls "not in workspace" + stale errgroup import in SCRATCHPAD only. Irrelevant
  to committed skill files (which contain zero Go code, only markdown). Ignore.

## Committed so far (10): foundation + B1(error-handling,defer-panic-recover,interfaces)
  + B2(concurrency-goroutines,channels-select,context) + B3(sync-primitives,race-and-memory-model,generics).

## B4 DONE (verified green, NOT yet committed → COMMIT NEXT):
- go-slices-and-maps (191L, aliasing bug reproduced+fixed by test, nil-map panic, randomized order proven)
- go-strings-bytes-runes (215L, stringintconv vet demo, len≠runecount proven)
- go-json (223L, omitempty-vs-omitzero difference demonstrated, float64 precision loss proven)

## Committed (16): foundation + B1..B5 (all Wave 1). B6 verified→committing now (naming-and-style,
   slog-logging, testing-tabledriven). After B6 = 19/25.

## PHASE 3 COMPLETE — all 25 skills drafted, verified, committed.
B7 (testing-advanced/modules/project-layout) + B8 (tooling/performance/version-feature-map) done.
Verified `new(expr)` Go 1.26 feature MYSELF (independent uncached run: new(42)→42, new(3+4)→7) after a
gopls diagnostic contradicted the agent's claim — gopls just doesn't grok 1.26 syntax; compiler+test pass.
Two skills (tooling, version-feature-map) carry a 4th domain-specific reference file
(ci-pipeline.md, version-table.md).

## PHASE 4 — audit DONE: PASS WITH WARNINGS (2 errors, 4 warnings)
Report: reports/skill-audit-golang.md. Clean across the board: all 25 have SKILL.md + common-mistakes
+ sources.yaml (+ 2 domain refs); frontmatter uniform; sources.yaml all parse w/ accessed 2026-06-25;
ZERO dangling cross-refs; citation density 11-43 links/skill; line counts 163-263.

### Fixing now:
- ERROR1+2: descriptions >1024 chars on go-race-and-memory-model (1139→956) and go-sync-primitives
  (1099→940). FIXED via Edit. → need to commit.
- WARNING1: go-error-handling missing "Who Suffers" section (plan-named). → ADD it, then commit.

### Reporting as known minor warnings (offer follow-up, not blocking):
- Who-suffers section in only 13/25 (Human Experience distributed by design per plan §6; TS set same shape).
- ~7 skills use bare `references/...` in inline PROSE (formal §Reference Files block correct everywhere).
- No TOC on common-mistakes.md files (all >100 lines).

## Coverage dimensions (audit): Technical Correctness / Testing Reality / Process Integration = STRONG.
Human Experience = thin (distributed, not owned) — the one real gap; candidate for a Wave 2 if Q wants.

## After fixes: commit the 2 desc fixes + go-error-handling who-suffers, then final report to Q.
Open Q for wrap: branch is master (not main) — keep or move/PR?

## Note for audit/wrap
- All 25 skills will be markdown-only (no Go code committed in repo — examples are inline in SKILL.md,
  verified to compile in throwaway scratchpad modules). Scratchpad gopls diagnostics = always ignorable.
- Branch = master (repo's current). main = nominal. Raise with Q at wrap: keep on master or move/PR.
- A few SKILL.md run 240-265L (concurrency cluster, sync, construction, iterators). Accepted.

## Pattern holding well
Every batch: 3 parallel combined research+draft agents, each WebFetches primary sources, writes
SKILL.md (~190-260L) + common-mistakes.md + sources.yaml, VERIFIES Go compiles+tests on 1.26, reports.
I verify files on disk + commit individually. Diagnostics noise (gopls "not in workspace") = scratchpad
only, always ignore. A few skills run 250-265L (concurrency/channels/sync) — accepted, more mechanics.

## Tasks (formal tool)
#1 research (DONE) → #2 plan (DONE) → #3 draft (in_progress, B2 verified→committing, B3 next) → #4 audit (blocked)
