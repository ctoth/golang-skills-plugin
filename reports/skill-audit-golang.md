# Skill Audit Report — Go Skills Collection (Phase 4)

**Date:** 2026-06-25
**Scope:** `plugins/golang/skills/` — 25 skills (SKILL.md + references/)
**Domain:** Idiomatic modern Go (1.22–1.26)
**Auditor role:** Phase 4 audit (analyst — find problems, not approve)
**Quality bar:** `go-idiomatic-discipline/SKILL.md` (policy root) + `reports/skill-plan-golang.md`

---

## Overall Verdict: PASS WITH WARNINGS

The collection is structurally sound and meets the quality bar on nearly every axis: all 25 skills
present, frontmatter consistent, reference files complete, sources.yaml valid and uniformly dated,
citation density high (11–43 primary-source links per SKILL.md), zero dangling cross-references.

**2 must-fix ERRORS** (both trivial: over-long `description` frontmatter — a hard Claude limit).
**4 WARNINGS** (the most substantive: `go-error-handling` is missing the required "who suffers"
section that the plan §6 explicitly mandated for it).

| | Count |
|---|---|
| Skills audited | 25 |
| ERRORS (must-fix) | 2 |
| WARNINGS (should-fix) | 4 |
| INFO | 2 |

Nothing here blocks shipping after the two one-line description trims. No content was modified.

---

## Per-Skill Table

Legend: FM = frontmatter (name matches dir / allowed-tools / compatibility / description). Refs =
common-mistakes.md + sources.yaml (+ domain ref where required). XRef = no dangling `go-` references.
WhoSuffers = explicit "Who Suffers" section heading present.

| Skill | Lines | FM | Refs | XRef | WhoSuffers | Notes |
|---|---|---|---|---|---|---|
| go-idiomatic-discipline | 163 | OK | OK | OK | YES | policy root; clean |
| go-error-handling | 216 | OK | OK | OK | **NO** | **missing who-suffers (plan §6 named its victim)** |
| go-defer-panic-recover | 193 | OK | OK | OK | YES | |
| go-interfaces | 229 | OK | OK | OK | YES | |
| go-concurrency-goroutines | 259 | OK | OK | OK | YES | inline ref uses bare `references/...` |
| go-channels-select | 263 | OK | OK | OK | YES | inline ref uses bare `references/...` |
| go-context | 220 | OK | OK | OK | YES | |
| go-sync-primitives | 263 | **ERR** | OK | OK | YES | **description 1062c > 1024** |
| go-race-and-memory-model | 223 | **ERR** | OK | OK | YES | **description 1104c > 1024**; inline bare ref |
| go-generics | 217 | OK | OK | OK | YES | |
| go-slices-and-maps | 191 | OK | OK | OK | YES | |
| go-strings-bytes-runes | 215 | OK | OK | OK | no | HE not foregrounded |
| go-json | 223 | OK | OK | OK | no | inline bare ref; HE not foregrounded |
| go-time | 202 | OK | OK | OK | no | HE not foregrounded |
| go-zero-values-and-construction | 243 | OK | OK | OK | YES | |
| go-iterators-rangefunc | 244 | OK | OK | OK | no | HE not foregrounded |
| go-naming-and-style | 219 | OK | OK | OK | YES | |
| go-slog-logging | 234 | OK | OK | OK | no | HE embedded in prose (on-call) but no heading |
| go-testing-tabledriven | 214 | OK | OK | OK | no | HE not foregrounded |
| go-testing-advanced | 165 | OK | OK | OK | no | HE not foregrounded |
| go-modules-and-versioning | 200 | OK | OK | OK | no | desc 1002c (near limit); HE not foregrounded |
| go-project-layout | 205 | OK | OK | OK | YES | inline bare ref |
| go-tooling-and-static-analysis | 201 | OK | OK+ci-pipeline.md | OK | no | inline bare refs; HE not foregrounded |
| go-performance | 195 | OK | OK | OK | no | desc 1011c (near limit); HE not foregrounded |
| go-version-feature-map | 184 | OK | OK+version-table.md | OK | no | inline bare refs; reference table skill |

All 25 line counts fall in 163–263 — none under ~120 (too thin), none over ~300 (bloated). The
concurrency cluster (channels 263, sync 263, goroutines 259) runs long as the plan predicted; legit.

---

## skill-audit Skill Findings (its own checklist, applied to the collection)

**1. Frontmatter Quality** — PASS. All 25: `name` lowercase-hyphen and matches dir; `description`
third-person, verb-led, with explicit trigger conditions ("Auto-invokes when…"); `allowed-tools:
Read, Glob, Grep` on every skill; no unknown fields. **Exception:** 2 descriptions exceed the
documented ≤1024-char limit (see ERRORS).

**2. Cross-Tool Compatibility** — PASS. `compatibility: "Claude Code, Codex CLI, Gemini CLI"` on all
25. Open-standard `name`/`description` are sufficient for Codex/Gemini. No Claude-only body
assumptions. Paths use forward slashes. `${CLAUDE_SKILL_DIR}` is the documented portable variable.

**3. Content Quality** — PASS. All bodies < 500 lines (max 263). Concrete wrong/right Go in every
skill. Imperative mood. **No authorial filler** — the only two `it's important to` hits are inside
verbatim primary-source quotes (Effective Go; the race-detector article), not the author's voice.

**4. Structure** — PASS with one collection WARNING. Clear headed sections; progressive disclosure
(overview in SKILL.md, depth in references/); reference files one level deep. **WARNING:** all 25
`common-mistakes.md` files are 200–333 lines (every one > 100) and **none has a table of contents**,
which the skill-audit structure check requires for reference files over 100 lines.

**5. Content Relevance** — PASS. Each skill targets high-density LLM failure modes (swallowed errors,
goroutine leaks, typed-nil, slice aliasing, `omitempty` vs `omitzero`, `string(int)`); descriptions
match bodies; no obvious "wastes context on the obvious" sections.

**6. Description–Body Alignment** — PASS. Descriptions state both what the skill guides and when it
auto-invokes; bodies deliver. No over-broad triggers spotted.

**7. Citation & Provenance** — PASS (strong). Spot-checked 8 skills: slices-and-maps 28 links,
naming-and-style 43, error-handling 20, json 16, time 11, performance 25, version-feature-map 18,
tooling 17 — essentially all to primary domains (go.dev, pkg.go.dev, staticcheck.dev,
golangci-lint.run, google.github.io, go-proverbs, github.com/uber-go, github.com/google/go-cmp).
The only off-list URLs are legitimate primaries (gofumpt's repo `github.com/mvdan/gofumpt`, Rob
Pike's `lysator.liu.se/c/pikestyle.html`) and `localhost:6060/debug/pprof/...` inside code examples.
`sources.yaml` + `common-mistakes.md` present in all 25. No invented/search-result sources.

**8/9. Coverage & Consistency** — PASS. Naming convention uniform (`go-` kebab-case). Scope
boundaries from plan §3 hold; no redundancy observed. Frontmatter and section-structure style are
consistent across the set (the lone inconsistency is the who-suffers heading, below).

---

## Additional Structural / Consistency Checks

**1. Frontmatter integrity** — All 25 have `name` (= dir), `allowed-tools: Read, Glob, Grep`,
`compatibility: "Claude Code, Codex CLI, Gemini CLI"`, and a `description` covering both what-it-guides
and when-it-invokes. Two descriptions are over the 1024-char limit (ERRORS below).

**2. Reference files present** — All 25 have `common-mistakes.md` + `sources.yaml`.
`go-tooling-and-static-analysis` has the 4th ref `ci-pipeline.md`; `go-version-feature-map` has
`version-table.md`. No missing files.

**3. sources.yaml validity** — All 25 parse as YAML and carry the full schema (name/url/type/
accessed/sections_used) on every entry; **every `accessed` value is 2026-06-25**. Source counts range
5 (context, slog) to 15 (sync-primitives). No schema violations.

**4. Cross-reference integrity** — PASS, no dangling refs. Every `go-<name>` token across all 25
SKILL.md files resolves to a real skill directory. The three non-directory `go-` tokens are all
legitimate non-skill references: `go-cmp` (the github.com/google/go-cmp library), `go-proverbs`
(go-proverbs.github.io), and `go-modules` (only ever appears as the full `go-modules-and-versioning`
skill name — no bare typo). No reference to a planned-but-renamed or non-existent skill.

**5. `${CLAUDE_SKILL_DIR}` usage** — The formal **Reference Files** section of all 25 uses
`${CLAUDE_SKILL_DIR}/references/...` correctly. **WARNING (minor):** ~7 skills (channels-select,
concurrency-goroutines, json, project-layout, race-and-memory-model, tooling, version-feature-map)
contain *inline prose* pointers written as bare `references/common-mistakes.md` /
`references/ci-pipeline.md` rather than the `${CLAUDE_SKILL_DIR}/` form. Cosmetic/consistency only —
the load-bearing reference-files section is correct everywhere.

**6. Citation density** — PASS (see skill-audit check 7). No skill reads as uncited assertion.

**7. Line counts** — All 163–263 (reported in the per-skill table). None thin, none bloated.

---

## Coverage-Dimensions Assessment (the skillbuilder 4)

| Dimension | Verdict | Evidence |
|---|---|---|
| **1. Technical Correctness** | **Strong (over-covered)** | errors, defer/panic, interfaces+typed-nil, the 5-skill concurrency cluster, generics, slices/maps, strings, json, time, construction/enums, iterators. Every skill carries wrong/right Go with inline primary citations. |
| **2. Human Experience** | **Adequate but uneven — the audit's main content gap** | 13/25 carry an explicit "Who Suffers When … Is Done Badly" section. 12 do not. Of those 12, only `go-slog-logging` embeds the lens in prose (the on-call log reader); the rest (error-handling, json, time, strings, iterators, both testing skills, modules, tooling, performance, version-feature-map) do not foreground a victim. Plan §6 accepted HE as "present in every relevant skill but owned by none," **but it also required each drafter to foreground the who-suffers lens — and named `go-error-handling`'s victim specifically** (the teammate who loses an afternoon to a `_ = err`). That skill has no such section. |
| **3. Testing Reality** | **Strong** | testing-tabledriven (structure, golden, cmp.Diff), testing-advanced (fuzz/bench/synctest, testify stance), race (-race/synctest), performance (benchmark discipline). "What bad looks like" is concretely shown via the 25 common-mistakes.md files and the error-message/naming/doc-quality guidance in error-handling and naming-and-style. |
| **4. Process Integration** | **Strong** | Activation points are explicit across the dev cycle: authoring (the technique skills, auto-invoke on writing `.go`), review ("make it idiomatic", "is this idiomatic"), and CI (tooling's `gofmt`/`vet`/lint/`govulncheck`/`-race` gate, race-in-CI, version-feature-map gating idioms on the `go` directive, modules lifecycle). |

**Well-covered:** Technical Correctness, Testing Reality, Process Integration.
**Thin / needs attention:** Human Experience — distributed by design, but the drafter-mandated
who-suffers section landed in only ~half the set, and is absent from the one Wave-1 skill (error-
handling) the plan called out by name.

---

## Prioritized Findings

### ERRORS (must-fix — 2)

1. **`go-race-and-memory-model` description = 1104 chars** — exceeds the documented 1024-char
   `description` limit. Risks truncation or rejection in strict skill loaders; trim ~80 chars.
   File: `C:\Users\Q\code\golang-skills-plugin\plugins\golang\skills\go-race-and-memory-model\SKILL.md`

2. **`go-sync-primitives` description = 1062 chars** — same limit, ~40 chars over. Trim.
   File: `C:\Users\Q\code\golang-skills-plugin\plugins\golang\skills\go-sync-primitives\SKILL.md`

### WARNINGS (should-fix — 4)

1. **`go-error-handling` has no "Who Suffers" section.** Sections jump from §10 Routing to §11
   Reference Files. Plan §6 explicitly named this skill's HE victim (the afternoon lost to a
   swallowed `_ = err`). §7 ("noise in the application logs") is the closest prose but does not
   foreground a human cost. This is the clearest miss against the drafter requirement.
   File: `...\plugins\golang\skills\go-error-handling\SKILL.md`

2. **No table of contents on any `common-mistakes.md`.** All 25 are 200–333 lines (each > 100), and
   the skill-audit structure check requires a TOC on reference files over 100 lines. Collection-wide.

3. **Who-suffers section inconsistent across the set (13/25).** Beyond error-handling (warning 1),
   11 more skills lack the section; only slog embeds the lens in prose. If the drafter contract was
   "every skill foregrounds who-suffers," the contract is ~half met. (If HE-distribution per plan §6
   was the accepted reality, downgrade the non-Wave-1 ones to INFO — but error-handling stays a
   warning because the plan named it.)

4. **Inline prose reference pointers use bare `references/...`** instead of
   `${CLAUDE_SKILL_DIR}/references/...` in ~7 skills (list in check 5 above). Cosmetic consistency;
   the formal Reference Files section is correct everywhere.

### INFO (2)

1. Two more descriptions sit just under the limit — `go-performance` (1011c) and
   `go-modules-and-versioning` (1002c). No action required, but they leave no headroom for edits.

2. Human Experience is the structurally thinnest dimension (acknowledged in plan §6). Acceptable, but
   it is the dimension to watch if the set ever expands.

---

## Bottom Line

Structurally this is a clean, citation-dense, internally consistent 25-skill set that matches the
`go-idiomatic-discipline` quality bar and the plan's scope map. Fix the two over-length descriptions
(mechanical), decide whether `go-error-handling` should gain the who-suffers section the plan
promised, and the collection passes without reservation.
