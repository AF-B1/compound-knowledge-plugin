# Shared interaction and context loading

Copy or reference this block from Compound Knowledge skills. Do not invent a separate runtime.

## Asking the user

Ask load-bearing questions using the platform's blocking question tool when available:

- `AskUserQuestion` in Claude Code (call `ToolSearch` with `select:AskUserQuestion` first if its schema isn't loaded)
- `request_user_input` in Codex
- `ask_question` in Antigravity CLI (`agy`)
- `ask_user` in Pi (requires the `pi-ask-user` extension)

Fall back to a numbered list in chat only when no blocking tool exists in the harness or the call errors. Never silently skip the question.

When falling back to chat, present **numbered options for the same load-bearing choices** you would have asked via the blocking tool. Do not replace an optioned choice with an open-ended prompt unless the question is genuinely open-ended.

When a skill documents a headless / pipeline / skip-questions mode, honor that mode and skip interactive prompts there only.

## Project context files

Load project context for conventions, data sources, and business context in this order:

1. The project's `CLAUDE.md` (when present)
2. Else the project's `AGENTS.md` and/or active project instruction files that supply those same roles

If a fallback file exists but does not supply conventions, data sources, or business context, note that project context roles are missing rather than treating file presence as sufficient. Skills still proceed; they just operate with less project-specific grounding.

## Plugin-bundled paths

Persona prompts under `agents/` and shared prose under `skills/_shared/` live in the **plugin package**, not the user's project.

When a skill says to read one of those files:

1. Take the absolute directory of the `SKILL.md` you loaded for this skill (`SKILL_DIR`).
2. Resolve the plugin root as `SKILL_DIR/../..` (parent of `skills/`).
3. Read the file from that plugin root (for example `$PLUGIN_ROOT/agents/research/past-work-researcher.md`).

Do **not** look for `agents/...` or `skills/_shared/...` under the user's project cwd unless you are editing this plugin repo itself.
