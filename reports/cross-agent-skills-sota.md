# Cross-Agent Skills SOTA Research

Date: 2026-07-01

## Question

How should this repository make its existing `SKILL.md` skills usable in Claude Code, Codex, and Google Antigravity without breaking the existing Claude marketplace?

## Sources Read

- OpenAI Codex Agent Skills documentation: https://developers.openai.com/codex/skills
- OpenAI Codex Build Plugins documentation: https://developers.openai.com/codex/plugins/build
- Agent Skills open specification: https://agentskills.io/specification
- Google Antigravity skills codelab: https://codelabs.developers.google.com/getting-started-with-antigravity-skills

## Findings

### 1. The portable unit is still the skill folder

The open Agent Skills specification defines a skill as a directory containing `SKILL.md`, with optional `scripts/`, `references/`, and `assets/`. The required frontmatter fields are `name` and `description`; optional fields include `compatibility` and `allowed-tools`.

Implication for this repo: keep the existing `plugins/*/skills/<skill-name>/SKILL.md` folders as the canonical source. Do not rewrite every skill into a different format for each agent.

### 2. Progressive disclosure is the shared design model

Codex and Antigravity both describe the same operational model: agents initially see lightweight skill metadata, then load the full `SKILL.md` when the task matches. This matches the existing skill descriptions and reference-file layout.

Implication for this repo: preserve focused `description` frontmatter and leave detailed material in `references/`. No new adapter layer is needed.

### 3. Codex now has native skills and plugins

Codex reads skill folders directly in local skill locations, but reusable distribution should use plugins. The current Codex plugin format requires a `.codex-plugin/plugin.json` at each plugin root. A repo-scoped marketplace lives at `.agents/plugins/marketplace.json`, and each entry points at an existing plugin folder with a `source.path`.

Implication for this repo: add `.codex-plugin/plugin.json` to `plugins/golang/` and `plugins/performant-golang/`, both pointing `skills` at `./skills/`. Add `.agents/plugins/marketplace.json` at repo root listing both existing plugin folders. This preserves the existing Claude package while giving Codex native install metadata.

### 4. Antigravity consumes direct skill folders

The Antigravity codelab describes skills as directory packages containing `SKILL.md` and optional support folders. It documents project-scope installation under `<project-root>/.agents/skills/` and global locations including `~/.gemini/config/skills/` and `~/.gemini/antigravity-cli/skills/`.

Implication for this repo: document copy/link installation from `plugins/<plugin>/skills/<skill-name>/` into Antigravity skill locations. Do not add a second tracked copy of all 59 skill folders under `.agents/skills/`; that would create drift.

### 5. Existing Claude behavior should remain untouched

Claude Code still uses the existing `.claude-plugin/marketplace.json` and each plugin's `.claude-plugin/plugin.json`. There is no reason to remove or rewrite those manifests.

Implication for this repo: additive packaging only. Keep `.claude-plugin/marketplace.json` and `plugins/*/.claude-plugin/plugin.json` intact, add Codex-native metadata beside them, and document Antigravity direct folder install.

### 6. Codex marketplace registration and plugin installation are separate

The Codex CLI accepts either a local repository path or an `owner/repo` source
with `codex plugin marketplace add`. That command registers the marketplace but
does not install its plugins. Installation is a second command using the plugin
and marketplace names from `.agents/plugins/marketplace.json`:

```text
codex plugin add <plugin>@<marketplace>
```

Implication for this repo: Codex installation instructions must register the
marketplace and then explicitly install both `golang@golang-skills-marketplace`
and `performant-golang@golang-skills-marketplace`. Verification must distinguish
an available plugin from one whose status is `installed, enabled`.

## Resulting Repository Shape

```text
.claude-plugin/marketplace.json       Claude marketplace
.agents/plugins/marketplace.json      Codex marketplace
plugins/
  golang/
    .claude-plugin/plugin.json        Claude plugin manifest
    .codex-plugin/plugin.json         Codex plugin manifest
    skills/<skill-name>/SKILL.md      Canonical skill folders
  performant-golang/
    .claude-plugin/plugin.json
    .codex-plugin/plugin.json
    skills/<skill-name>/SKILL.md
```

## Validation Strategy

- Parse all JSON manifests.
- Run the Codex plugin validator against each plugin root.
- Verify the Claude manifests still exist and still list both original plugin sources.
- Verify README install instructions name Claude Code, Codex, and Antigravity separately.
- Register the local Codex marketplace, install each plugin, and verify both are reported as `installed, enabled`.
