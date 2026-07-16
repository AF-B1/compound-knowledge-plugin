---
title: Cursor Plugin Packaging for Compound Knowledge - Plan
type: feat
date: 2026-07-16
topic: cursor-plugin-packaging
artifact_contract: ce-unified-plan/v1
artifact_readiness: implementation-ready
product_contract_source: ce-brainstorm
execution: code
---

# Cursor Plugin Packaging for Compound Knowledge - Plan

## Goal Capsule

- **Objective:** Make Compound Knowledge installable in Cursor like Compound Engineering (`/add-plugin`), with Cursor-friendly slash commands and a starter skill that orients the user to the existing knowledge loop.
- **Product authority:** The Product Contract below. The Planning Contract and Implementation Units define how it is built; the Product Contract wins on conflict.
- **Stop conditions:** Surface a blocker instead of guessing if Cursor marketplace listing for CK cannot use the same `/add-plugin` channel as CE (R1 gate), or if a change would redesign knowledge-loop outcomes.
- **Execution profile:** Plugin packaging and skill-prose work in this repo (manifests, skill content, docs). No separate application runtime.
- **Open blockers:** None. Marketplace publish acceptance is gated verification after packaging lands, not a product blocker for implementation.

**Product Contract preservation:** unchanged from post–doc-review Product Contract (R1–R11, F1–F2, AE1–AE7).

---

## Product Contract

### Summary

Ship Compound Knowledge as a Cursor marketplace plugin: install via `/add-plugin`, invoke with Cursor-friendly slash names, and run a starter skill that shows the command menu plus recommended loop order. Keep knowledge-loop outcomes unchanged. Prefer Cursor UX over Claude slash-name parity. Read broader project context files when `CLAUDE.md` is absent. Defer Codex packaging and a smarter starter.

### Problem Frame

Compound Knowledge today is Claude Code–only: Claude marketplace packaging, Claude-oriented install docs, `AskUserQuestion`-only prompts, and `CLAUDE.md` as the project-context file. Cursor users who will not use Claude cannot install or run the loop the way they already run Compound Engineering. The cost is that the knowledge-work sibling plugin stays unreachable in the harness they actually use, even though the workflow itself already exists in the repo.

### Key Decisions

- **Cursor marketplace install is the v1 bar.** Success means `/add-plugin`-style install, not a manual local-only skill drop.
- **Starter skill orients; it does not redesign the loop.** One command prints the skill menu and recommended order from the existing README loop.
- **Cursor-friendly slash names win over Claude name compatibility.** Hyphen-style names (e.g. `kw-brainstorm`) are in scope even if Claude Code slash parity breaks.
- **Claude Code marketplace install may remain.** Packaging for Claude is not actively removed; slash naming is allowed to diverge. Claude slash-name parity is not a success criterion.
- **Project context is multi-file.** When `CLAUDE.md` is missing, skills also use common Cursor/project instruction files such as `AGENTS.md` for the same context roles (conventions, data sources, business context).
- **Minimal packaging now; CE-shaped full reshape later if needed.** Do not take the full multi-platform restructure as a prerequisite for Cursor install. If planning proves minimal packaging cannot meet R1–R3, reopen Key Decisions rather than auto-expanding this ship into a full reshape.
- **Smart starter is deferred.** Inspecting `plans/` / `docs/knowledge/` to recommend the next step is a follow-up, not v1.

### Actors

- A1. Cursor knowledge worker (primary) — wants the CK loop via slash commands without using Claude Code.
- A2. Existing Claude Code CK user — may keep the Claude install path; may see slash-name divergence.
- A3. Agent running CK skills — must ask questions and load project context in Cursor without Claude-only tools/files.

### Requirements

**Install and discovery**

- R1. A Cursor user can install Compound Knowledge through Cursor's plugin marketplace flow equivalent to Compound Engineering's `/add-plugin compound-engineering` experience (plugin id/name to be finalized in planning).
- R2. After install, the six loop skills are slash-invocable in Cursor under Cursor-friendly names (hyphen form such as `kw-brainstorm`, not colon form `kw:brainstorm`).
- R3. Install and getting-started docs describe the Cursor path as a first-class install option, not Claude-only. Claude install docs that remain must note the divergent (hyphen) slash names.

**Starter orientation**

- R4. A new starter skill (name finalized in planning, e.g. `kw-start` or `kw-setup`) prints a menu of available CK commands and the recommended loop order from the existing product loop.
- R5. The starter skill's recommended order matches the documented loop: brainstorm → plan → confidence → review → work → compound, noting confidence is callable anytime.
- R6. The starter skill is static orientation in v1: command list + recommended steps. It does not inspect repo state to choose the next step.

**Harness and context compatibility**

- R7. Interactive prompts in CK skills work in Cursor without requiring Claude Code's `AskUserQuestion` tool alone — skills use a multi-harness question pattern (Claude tool when present; chat fallback otherwise) so Cursor sessions are not blocked. The non-Claude fallback must present numbered options for the same load-bearing choices the skill would have asked via `AskUserQuestion`; R9's unchanged outcomes do not waive that questioning shape.
- R8. Skills and agents that load project context try `CLAUDE.md` and, when absent, also use common Cursor/project instruction files such as `AGENTS.md` (and equivalent project instruction sources the planner identifies as already conventional). Fallbacks count only when used for the same context roles currently documented for `CLAUDE.md` (conventions, data sources, business context); if a fallback file exists but lacks those roles, skills must note missing project context rather than treating file presence as sufficient.
- R9. The knowledge loop's product behavior stays as currently documented; this ship does not redesign brainstorm/plan/review/work/compound outcomes.
- R10. Skills that today dispatch Claude-qualified Task agents (`compound-knowledge:review:*` / `compound-knowledge:research:*`) must use a Cursor-compatible dispatch pattern in v1, following Compound Engineering's generic-subagent + in-skill prompt-file approach. The five `agents/` personas are in-scope packaging/skill-prose work alongside R7–R8.

**Claude coexistence**

- R11. Claude Code marketplace packaging is not actively removed in this ship. Claude slash-name parity is not a success criterion. Claude install/getting-started docs that remain must warn about the divergent hyphen names.

### Key Flows

- F1. First Cursor install and orientation
  - **Trigger:** User installs CK via Cursor `/add-plugin` (or marketplace equivalent) and runs the starter skill.
  - **Actors:** A1, A3.
  - **Steps:** Plugin installs; user invokes starter skill; agent shows command menu + recommended loop order (R4, R5); user picks a loop skill by slash name (R2).
  - **Outcome:** User knows which commands exist and which order to try without reading the full README.

- F2. Running a loop skill without Claude-only coupling
  - **Trigger:** User runs a loop skill (e.g. brainstorm or plan) in Cursor on a project that may lack `CLAUDE.md`.
  - **Actors:** A1, A3.
  - **Steps:** Skill loads available project context per R8; asks needed questions via multi-harness prompts (R7); uses Cursor-compatible agent dispatch when the skill needs review/research personas (R10); produces the skill's existing documented outcome (R9).
  - **Outcome:** Loop step completes in Cursor without Claude Code.

### Acceptance Examples

- AE1. **Covers R1, R2, R4, R5.** Given CK is installed in Cursor via marketplace/`/add-plugin`, when the user runs the starter skill, then chat shows the available CK commands and the recommended order brainstorm → plan → confidence → review → work → compound, and the user can invoke those skills with Cursor-friendly slash names.
- AE2. **Covers R7.** Given a Cursor session with no Claude `AskUserQuestion` tool, when a skill needs a load-bearing user choice, then it presents numbered options for that same choice (or equivalent optioned prompt) and continues.
- AE3. **Covers R8.** Given a project with `AGENTS.md` but no `CLAUDE.md`, when review/plan skills load project context, then they use `AGENTS.md` (or the planned equivalent) for conventions / data sources / business context when that file supplies those roles; if it does not, they note missing project context rather than treating file presence alone as sufficient.
- AE4. **Covers R6, R9.** Given a repo with existing plans or knowledge files, when the user runs the v1 starter skill, then it still shows the static menu/order and does not claim a computed "next step" from repo state; loop skill outcomes remain as currently documented.
- AE5. **Covers R3.** Given docs are updated for this ship, when a new Cursor user opens install/getting-started docs, then they find a first-class marketplace/`/add-plugin` path that is not Claude-only.
- AE6. **Covers Success Criteria / F2.** Given CK is installed in Cursor, when the user runs brainstorm or plan, then the skill produces its currently documented outcome without Claude Code.
- AE7. **Covers R11.** Given Claude marketplace packaging remains, when a Claude Code user reads remaining Claude install docs, then those docs warn that slash names use the divergent hyphen form.

### Success Criteria

- After `/add-plugin` (or Cursor marketplace equivalent), the starter skill alone is enough for a new Cursor user to see commands and recommended steps without reading the README first.
- A full loop step (at least starter + one of brainstorm/plan) runs end-to-end in Cursor without Claude Code.
- Cursor install docs present the Cursor path as first-class (not Claude-only).
- Claude Code marketplace packaging is not deleted as part of this ship; Claude slash-name parity is not required for success.

### Scope Boundaries

**Deferred for later**

- Codex packaging and Codex install docs
- Smarter starter that inspects `plans/` / `docs/knowledge/` and recommends the next step
- Full CE-shaped multi-platform repo reshape
- Redesign of the knowledge-work loop itself

**Outside this ship**

- Making CK depend on Claude Code or Claude-only APIs for the Cursor path
- Dropping the knowledge loop or replacing it with Compound Engineering skills

### Dependencies / Assumptions

- Compound Engineering's Cursor packaging and multi-harness question pattern are the adjacent reference for install UX and prompt fallbacks (observed in the installed CE plugin, not copied blindly).
- The repo currently ships Claude-only packaging (`.claude-plugin` only), colon-style skill names (`kw:brainstorm`), `AskUserQuestion` in all six skills, Claude-qualified Task agent IDs in loop skills, and `CLAUDE.md` as the documented project-context file (verified 2026-07-16).
- Assumption: Cursor marketplace publication/listing mechanics can follow CE's path closely enough that "installable like CE" is achievable without inventing a new distribution channel.
- R1 is gated on verifying that Compound Knowledge can be listed and installed via the same Cursor marketplace / `/add-plugin` channel Compound Engineering uses; if that channel is unavailable for CK, stop and reopen Scope Boundaries before treating any non-marketplace path as meeting R1.
- Assumption: hyphenating skill names is acceptable product change for Claude Code users in exchange for Cursor slash UX.

### Outstanding Questions

**Deferred (non-blocking)**

- Exact Cursor marketplace listing display copy and logo assets (use existing README branding until a logo exists).
- Whether a future Codex pass should mirror CE's `.codex-plugin` shape once Cursor ship is stable.

### Sources / Research

- Current CK packaging and Claude coupling: `.claude-plugin/marketplace.json`, `plugins/compound-knowledge/.claude-plugin/plugin.json`, `plugins/compound-knowledge/README.md`, six `skills/kw-*/SKILL.md`, review/research agents under `agents/`.
- Cursor Plugins reference: nested multi-plugin repos use root `.cursor-plugin/marketplace.json` with per-plugin `source` paths; skill `name` is kebab-case ([cursor.com/docs/reference/plugins](https://cursor.com/docs/reference/plugins)).
- Adjacent CE Cursor packaging from the installed Compound Engineering plugin (`.cursor-plugin/`, hyphen skill names, multi-harness question instructions, generic-subagent + prompt-file dispatch).

---

## Planning Contract

### Key Technical Decisions

- **KTD-1. Nested Cursor marketplace, not root-native reshape.** Keep `plugins/compound-knowledge/` as the plugin root. Add repo-root `.cursor-plugin/marketplace.json` with plugin entry `name: compound-knowledge`, `source: "./plugins/compound-knowledge"`, plus `plugins/compound-knowledge/.cursor-plugin/plugin.json`. Matches the existing Claude nested layout and Cursor's documented multi-plugin resolution. Rejected CE-style `source: "."` root-native move for v1 (higher carrying cost; reopen only if local/marketplace install fails R1).
- **KTD-2. Shared skill `name:` becomes hyphen form.** Update each skill frontmatter `name:` from `kw:brainstorm` → `kw-brainstorm` (and peers). Cursor skill names are kebab-case; directories are already `skills/kw-*`. Claude slash parity may break; accepted per Product Contract.
- **KTD-3. Starter skill is `kw-start`.** Orientation-only (menu + recommended order). Not `kw-setup` — avoids implying CE-style environment diagnostics.
- **KTD-4. Shared harness preamble, not a new runtime.** Add a short reusable instruction block (inline or via a small `skills/_shared/` / `references/` snippet copied into skills) covering: (1) multi-harness questions — Claude `AskUserQuestion` when available, else numbered chat options; (2) project-context load order — `CLAUDE.md` then `AGENTS.md` / project instructions for the same roles, with an explicit “missing context roles” note when files lack them. Do not invent a shared executable framework.
- **KTD-5. Agent dispatch becomes generic subagent + seed from `agents/` files.** Replace `Task` agent type IDs (`compound-knowledge:review:*` / `compound-knowledge:research:*`) in `kw-plan`, `kw-review`, and `kw-compound` with “read the persona markdown at `agents/...` and dispatch a generic subagent seeded with that prompt,” matching CE. Keep the five persona files in place; do not delete Claude packaging.
- **KTD-6. Plugin id for `/add-plugin` is `compound-knowledge`.** Align marketplace `name`, plugin manifest `name`, and docs. Display name may be “Compound Knowledge”.
- **KTD-7. Version and changelog discipline extends to Cursor manifests.** Bump plugin version and update `CHANGELOG.md` / README counts; version Cursor plugin.json in lockstep with `.claude-plugin/plugin.json`. Update `AGENTS.md` versioning checklist accordingly.

### Assumptions

- Cursor discovers skills from the plugin's `skills/*/SKILL.md` via folder discovery when `skills` is omitted or points at `./skills/`.
- Local Cursor plugin install (symlink/copy under `~/.cursor/plugins/local/`) is an acceptable interim verification path before marketplace publish acceptance.
- `AGENTS.md` at the *user project* (not the plugin's own `AGENTS.md`) is the primary Claude.md fallback for context roles; plugin-internal docs stay developer-facing.

### Sequencing

1. U1 manifests → enables local Cursor install of something
2. U2 rename + U3 starter → slash surface + orientation
3. U4 harness + U5 context + U6 agent dispatch → loop skills usable in Cursor
4. U7 docs/versioning → first-class install narrative
5. U8 verification → R1 gate / smoke

### Risks

- Marketplace manual review may delay public `/add-plugin` even when packaging is correct — mitigate with local-plugin smoke first; treat publish as gated verification.
- Shared hyphen `name:` may surprise Claude Code users — mitigate with R11 docs warning, not dual frontmatter.
- Incomplete agent-dispatch migration leaves plan/review/compound half-broken in Cursor — U6 is required before claiming AE6 for those skills; brainstorm/confidence/work may smoke earlier.

---

## Implementation Units

### U1. Cursor marketplace manifests

- **Goal:** CK is discoverable/installable as a Cursor plugin from this repo's packaging layout.
- **Requirements:** R1, R11 (do not remove Claude manifests)
- **Files:**
  - Create: `.cursor-plugin/marketplace.json`
  - Create: `plugins/compound-knowledge/.cursor-plugin/plugin.json`
  - Leave: `.claude-plugin/marketplace.json`, `plugins/compound-knowledge/.claude-plugin/plugin.json`
- **Approach:** Mirror CE Cursor marketplace field shapes (name, owner, plugins[].source) but keep nested `source: "./plugins/compound-knowledge"`. Plugin manifest: `name: compound-knowledge`, display-friendly description/keywords, version matching Claude plugin.json.
- **Patterns:** CE `.cursor-plugin/marketplace.json` + Cursor docs multi-plugin example; existing CK Claude marketplace.json.
- **Test scenarios:**
  1. Root marketplace.json lists exactly one plugin named `compound-knowledge` with nested source path.
  2. Nested plugin.json `name`/`version` match Claude plugin.json name/version after bump coordination with U7.
  3. Claude marketplace files still present and valid JSON.
- **Verification:** JSON parse + path existence; local Cursor install smoke deferred to U8.

### U2. Hyphen skill names

- **Goal:** Loop skills expose Cursor-friendly slash identifiers.
- **Requirements:** R2, R11
- **Files:**
  - Modify: `plugins/compound-knowledge/skills/kw-*/SKILL.md` frontmatter `name:`
  - Modify: `plugins/compound-knowledge/AGENTS.md`, `plugins/compound-knowledge/README.md`, root `README.md` (slash examples)
- **Approach:** Set `name: kw-brainstorm|kw-plan|kw-confidence|kw-review|kw-work|kw-compound`. Update docs/examples from `/kw:…` to `/kw-…`. Do not rename skill directories.
- **Test scenarios:**
  1. Every loop skill frontmatter `name` is kebab-case without `:`.
  2. README loop diagram uses hyphen slash forms.
  3. No remaining `name: kw:` frontmatter in skills/.
- **Verification:** `rg '^name: kw:' plugins/compound-knowledge/skills` returns empty.

### U3. `kw-start` starter skill

- **Goal:** One command orients a new Cursor user with menu + recommended order.
- **Requirements:** R4, R5, R6, AE1, AE4
- **Files:**
  - Create: `plugins/compound-knowledge/skills/kw-start/SKILL.md`
  - Modify: README component counts / loop docs to mention starter
- **Approach:** Static output listing `/kw-brainstorm` … `/kw-compound` with one-line purpose each, then recommended order (brainstorm → plan → confidence → review → work → compound; confidence anytime). No repo inspection for “next step.”
- **Test scenarios:**
  1. Skill exists with `name: kw-start`.
  2. Skill text includes all six loop commands and the recommended order.
  3. Skill text does not instruct inspecting `plans/` or `docs/knowledge/` to choose next step.
- **Verification:** Manual read of SKILL.md; Cursor slash presence in U8.

### U4. Multi-harness question pattern

- **Goal:** Skills can ask load-bearing questions in Cursor without Claude-only tools.
- **Requirements:** R7, AE2
- **Files:**
  - Modify: all seven skills under `plugins/compound-knowledge/skills/*/SKILL.md` (six loop + `kw-start` if it asks questions)
  - Optional create: shared snippet e.g. `plugins/compound-knowledge/skills/_shared/interaction.md` referenced/copied
- **Approach:** Replace bare “Use AskUserQuestion” with CE-style multi-harness instructions + numbered-list fallback; require optioned prompts for the same choices. Keep pipeline/headless “skip questions” behavior where already present.
- **Test scenarios:**
  1. No skill instructs AskUserQuestion as the only path without a chat fallback.
  2. Fallback language requires numbered options for load-bearing choices.
  3. Existing headless/skip-question modes still documented where they existed.
- **Verification:** `rg -n 'AskUserQuestion' plugins/compound-knowledge/skills` shows multi-harness context on each hit.

### U5. Multi-file project context

- **Goal:** Skills/agents load useful project context when `CLAUDE.md` is absent.
- **Requirements:** R8, AE3
- **Files:**
  - Modify: skills that mention `CLAUDE.md` (`kw-plan`, `kw-review`, `kw-work`, others as found)
  - Modify: `agents/review/*.md`, README/SECURITY context bullets
  - Modify: `AGENTS.md` design principle that currently says context comes only from user's CLAUDE.md
- **Approach:** Document load order: project `CLAUDE.md` → else `AGENTS.md` / active project instructions for conventions, data sources, business context. If files exist but lack those roles, note missing context rather than treating presence as success.
- **Test scenarios:**
  1. Skills no longer claim CLAUDE.md is the only context file.
  2. Agents mention the same fallback roles.
  3. Explicit “missing roles” behavior is stated.
- **Verification:** Grep + manual AE3 scenario during U8.

### U6. Cursor-compatible agent dispatch

- **Goal:** Plan/review/compound research and review personas run in Cursor.
- **Requirements:** R10, R9, AE6 (for plan/review paths)
- **Files:**
  - Modify: `plugins/compound-knowledge/skills/kw-plan/SKILL.md`
  - Modify: `plugins/compound-knowledge/skills/kw-review/SKILL.md`
  - Modify: `plugins/compound-knowledge/skills/kw-compound/SKILL.md`
  - Keep: `plugins/compound-knowledge/agents/**/*.md` as prompt assets
- **Approach:** Replace typed Task agent IDs with “read persona file; dispatch generic subagent seeded with full content + task context.” Prefer parallel dispatch where skills already parallelize. Do not require Claude plugin agent registration.
- **Test scenarios:**
  1. No remaining `compound-knowledge:review:` or `compound-knowledge:research:` Task type strings in skills.
  2. Each former Task site names the concrete `agents/...` path to seed.
  3. Persona files remain and still describe the same review/research jobs.
- **Verification:** Grep for old Task IDs empty; smoke `kw-plan` or `kw-review` in Cursor during U8.

### U7. Docs, privacy/security, versioning

- **Goal:** Cursor install is first-class; Claude users are warned; versions stay coherent.
- **Requirements:** R3, R11, AE5, AE7
- **Files:**
  - Modify: root `README.md`, `plugins/compound-knowledge/README.md`
  - Modify: `PRIVACY.md`, `SECURITY.md` (root + plugin as applicable)
  - Modify: `plugins/compound-knowledge/CHANGELOG.md`
  - Modify: both plugin.json version fields + `AGENTS.md` versioning checklist (include `.cursor-plugin/plugin.json`)
- **Approach:** Add Cursor `/add-plugin compound-knowledge` (or marketplace search) as primary install for Cursor users; keep Claude `/plugin` instructions with hyphen-name warning. Update privacy “runs in Claude Code session” wording to harness-agnostic local session language.
- **Test scenarios:**
  1. Cursor install path appears before or equal to Claude, not buried.
  2. Claude docs warn about hyphen slash names.
  3. Changelog records Cursor packaging + starter + harness changes; versions match across Claude/Cursor plugin.json.
- **Verification:** Manual doc read; version string equality check.

### U8. Verification and R1 gate

- **Goal:** Prove Cursor usability and respect the marketplace gate.
- **Requirements:** R1 gate, Success Criteria, AE1, AE2, AE6
- **Files:** None required beyond test notes in PR; optional checklist in CHANGELOG/PR body.
- **Approach:**
  1. Local Cursor install of the plugin (marketplace local or `~/.cursor/plugins/local` copy of `plugins/compound-knowledge` with manifests).
  2. Run `/kw-start` — confirm menu + order.
  3. Run `/kw-brainstorm` or `/kw-plan` through one interactive question using numbered fallback if needed.
  4. Before claiming public R1 done: confirm listing/submit path at cursor.com/marketplace/publish (or team marketplace). If unavailable for CK, stop and reopen Scope Boundaries — do not redefine success as local-only.
- **Test scenarios:**
  1. Starter smoke (AE1).
  2. Question fallback smoke (AE2).
  3. One loop skill outcome smoke (AE6).
  4. Explicit pass/fail note on marketplace channel gate.
- **Verification:** PR checklist completed by implementer; gate failure blocks “R1 done” claim.

---

## Verification Contract

| Check | Command / action | Applies to |
|-------|------------------|------------|
| No colon skill names | `rg '^name: kw:' plugins/compound-knowledge/skills` → empty | U2 |
| No typed Task agent IDs | `rg -e 'compound-knowledge:review:' -e 'compound-knowledge:research:' plugins/compound-knowledge/skills` → empty | U6 |
| Manifests exist | `test -f .cursor-plugin/marketplace.json && test -f plugins/compound-knowledge/.cursor-plugin/plugin.json` | U1 |
| Version lockstep | Claude and Cursor plugin.json `version` fields equal | U7 |
| JSON validity | `jq .` on both Cursor manifests | U1 |
| Local Cursor smoke | Install plugin locally; run `/kw-start` then one loop skill | U8 |
| Marketplace gate | Document publish/list attempt or blocker reopen | U8 |

---

## Definition of Done

- All units U1–U8 complete or explicitly blocked only on the R1 marketplace gate (with Scope Boundaries reopened if gate fails).
- Product acceptance examples AE1–AE7 addressed in docs and/or smoke notes.
- Claude marketplace packaging still present.
- CHANGELOG and versions updated.
- PR describes Cursor install path and Claude hyphen-name warning.
