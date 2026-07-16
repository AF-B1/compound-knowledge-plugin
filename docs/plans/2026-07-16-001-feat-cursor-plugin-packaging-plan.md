---
title: Cursor Plugin Packaging for Compound Knowledge - Plan
type: feat
date: 2026-07-16
topic: cursor-plugin-packaging
artifact_contract: ce-unified-plan/v1
artifact_readiness: requirements-only
product_contract_source: ce-brainstorm
execution: code
---

# Cursor Plugin Packaging for Compound Knowledge - Plan

## Goal Capsule

- **Objective:** Make Compound Knowledge installable in Cursor like Compound Engineering (`/add-plugin`), with Cursor-friendly slash commands and a starter skill that orients the user to the existing knowledge loop.
- **Product authority:** The Product Contract below. Implementation detail is deferred to planning.
- **Open blockers:** None that block planning.
- **Execution profile:** Plugin packaging and skill-prose work in this repo (manifests, skill content, docs). No separate application runtime.

---

## Product Contract

### Summary

Ship Compound Knowledge as a Cursor marketplace plugin: install via `/add-plugin`, invoke with Cursor-friendly slash names, and run a starter skill that shows the command menu plus recommended loop order. Keep the documented knowledge loop unchanged. Prefer Cursor UX over Claude slash-name parity. Read broader project context files when `CLAUDE.md` is absent. Defer Codex packaging and a smarter starter.

### Problem Frame

Compound Knowledge today is Claude Code–only: Claude marketplace packaging, Claude-oriented install docs, `AskUserQuestion`-only prompts, and `CLAUDE.md` as the project-context file. Cursor users who will not use Claude cannot install or run the loop the way they already run Compound Engineering. The cost is that the knowledge-work sibling plugin stays unreachable in the harness they actually use, even though the workflow itself already exists in the repo.

### Key Decisions

- **Cursor marketplace install is the v1 bar.** Success means `/add-plugin`-style install, not a manual local-only skill drop.
- **Starter skill orients; it does not redesign the loop.** One command prints the skill menu and recommended order from the existing README loop.
- **Cursor-friendly slash names win over Claude name compatibility.** Hyphen-style names (e.g. `kw-brainstorm`) are in scope even if Claude Code slash parity breaks.
- **Claude Code marketplace install may remain.** Packaging for Claude is not actively removed; slash naming is allowed to diverge.
- **Project context is multi-file.** When `CLAUDE.md` is missing, skills also use common Cursor/project instruction files such as `AGENTS.md`.
- **Minimal packaging now; CE-shaped full reshape later if needed.** Do not take the full multi-platform restructure as a prerequisite for Cursor install.
- **Smart starter is deferred.** Inspecting `plans/` / `docs/knowledge/` to recommend the next step is a follow-up, not v1.

### Actors

- A1. Cursor knowledge worker (primary) — wants the CK loop via slash commands without using Claude Code.
- A2. Existing Claude Code CK user — may keep the Claude install path; may see slash-name divergence.
- A3. Agent running CK skills — must ask questions and load project context in Cursor without Claude-only tools/files.

### Requirements

**Install and discovery**

- R1. A Cursor user can install Compound Knowledge through Cursor's plugin marketplace flow equivalent to Compound Engineering's `/add-plugin compound-engineering` experience (plugin id/name to be finalized in planning).
- R2. After install, the six loop skills are slash-invocable in Cursor under Cursor-friendly names (hyphen form such as `kw-brainstorm`, not colon form `kw:brainstorm`).
- R3. Install and getting-started docs describe the Cursor path as a first-class install option, not Claude-only.

**Starter orientation**

- R4. A new starter skill (name finalized in planning, e.g. `kw-start` or `kw-setup`) prints a menu of available CK commands and the recommended loop order from the existing product loop.
- R5. The starter skill's recommended order matches the documented loop: brainstorm → plan → confidence → review → work → compound, noting confidence is callable anytime.
- R6. The starter skill is static orientation in v1: command list + recommended steps. It does not inspect repo state to choose the next step.

**Harness and context compatibility**

- R7. Interactive prompts in CK skills work in Cursor without requiring Claude Code's `AskUserQuestion` tool alone — skills use a multi-harness question pattern (Claude tool when present; chat fallback otherwise) so Cursor sessions are not blocked.
- R8. Skills and agents that load project context try `CLAUDE.md` and, when absent, also use common Cursor/project instruction files such as `AGENTS.md` (and equivalent project instruction sources the planner identifies as already conventional).
- R9. The knowledge loop's product behavior stays as currently documented; this ship does not redesign brainstorm/plan/review/work/compound outcomes.

**Claude coexistence**

- R10. Claude Code marketplace install is not actively removed in this ship. Slash-name and prompt-pattern changes may break Claude slash parity; that trade-off is accepted.

### Key Flows

- F1. First Cursor install and orientation
  - **Trigger:** User installs CK via Cursor `/add-plugin` (or marketplace equivalent) and runs the starter skill.
  - **Actors:** A1, A3.
  - **Steps:** Plugin installs; user invokes starter skill; agent shows command menu + recommended loop order (R4, R5); user picks a loop skill by slash name (R2).
  - **Outcome:** User knows which commands exist and which order to try without reading the full README.

- F2. Running a loop skill without Claude-only coupling
  - **Trigger:** User runs a loop skill (e.g. brainstorm or plan) in Cursor on a project that may lack `CLAUDE.md`.
  - **Actors:** A1, A3.
  - **Steps:** Skill loads available project context per R8; asks needed questions via multi-harness prompts (R7); produces the skill's existing documented outcome (R9).
  - **Outcome:** Loop step completes in Cursor without Claude Code.

### Acceptance Examples

- AE1. **Covers R1, R2, R4, R5.** Given CK is installed in Cursor via marketplace/`/add-plugin`, when the user runs the starter skill, then chat shows the available CK commands and the recommended order brainstorm → plan → confidence → review → work → compound, and the user can invoke those skills with Cursor-friendly slash names.
- AE2. **Covers R7.** Given a Cursor session with no Claude `AskUserQuestion` tool, when a skill needs a user choice, then it still presents a usable question (chat numbered options or equivalent) and continues.
- AE3. **Covers R8.** Given a project with `AGENTS.md` but no `CLAUDE.md`, when review/plan skills load project context, then they use `AGENTS.md` (or the planned equivalent) rather than proceeding as if no project context exists.
- AE4. **Covers R6, R9.** Given a repo with existing plans or knowledge files, when the user runs the v1 starter skill, then it still shows the static menu/order and does not claim a computed "next step" from repo state; loop skill outcomes remain as currently documented.

### Success Criteria

- After `/add-plugin` (or Cursor marketplace equivalent), the starter skill alone is enough for a new Cursor user to see commands and recommended steps without reading the README first.
- A full loop step (at least starter + one of brainstorm/plan) runs end-to-end in Cursor without Claude Code.
- Claude Code marketplace install is not deleted as part of this ship.

### Scope Boundaries

**Deferred for later**

- Codex packaging and Codex install docs
- Smarter starter that inspects `plans/` / `docs/knowledge/` and recommends the next step
- Full CE-shaped multi-platform repo reshape as a prerequisite (only if planning proves minimal Cursor packaging cannot meet R1–R3)
- Redesign of the knowledge-work loop itself

**Outside this ship**

- Making CK depend on Claude Code or Claude-only APIs for the Cursor path
- Dropping the knowledge loop or replacing it with Compound Engineering skills

### Dependencies / Assumptions

- Compound Engineering's Cursor packaging and multi-harness question pattern are the adjacent reference for install UX and prompt fallbacks (observed in the installed CE plugin, not copied blindly).
- The repo currently ships Claude-only packaging (`.claude-plugin` only), colon-style skill names (`kw:brainstorm`), `AskUserQuestion` in all six skills, and `CLAUDE.md` as the documented project-context file (verified 2026-07-16).
- Assumption: Cursor marketplace publication/listing mechanics can follow CE's path closely enough that "installable like CE" is achievable without inventing a new distribution channel.
- Assumption: hyphenating skill names is acceptable product change for Claude Code users in exchange for Cursor slash UX.

### Outstanding Questions

**Deferred to Planning**

- Exact Cursor plugin id/display name and manifest layout (nested `plugins/compound-knowledge` vs CE-like root-native).
- Final starter skill name (`kw-start` vs `kw-setup` vs other).
- Exact set of fallback project-context filenames beyond `AGENTS.md`.
- How much of each skill's prompt text must change for multi-harness questions vs a shared preamble pattern.
- Whether Claude Code docs keep showing colon names, dual-document both, or switch entirely to hyphen names.

### Sources / Research

- Current CK packaging and Claude coupling: `.claude-plugin/marketplace.json`, `plugins/compound-knowledge/.claude-plugin/plugin.json`, `plugins/compound-knowledge/README.md`, six `skills/kw-*/SKILL.md`, review agents referencing `CLAUDE.md`.
- Adjacent CE Cursor/Codex packaging patterns from the installed Compound Engineering plugin (`.cursor-plugin/`, `.codex-plugin/`, hyphen skill names, multi-harness question instructions).
- Grounding dossier from brainstorm: `/tmp/compound-engineering/ce-brainstorm/ck-multiplatform/grounding.md` (session-local).
