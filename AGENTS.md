# AGENTS.md

This repository is the **Compound Knowledge** plugin marketplace for [Claude Code](https://claude.ai/claude-code). It is a content/plugin repo: 100% markdown prompts (skills + agents) and JSON manifests. There is **no application server, database, package manager, build step, or automated test suite**.

- Marketplace manifest: `.claude-plugin/marketplace.json`
- The plugin itself: `plugins/compound-knowledge/` (6 skills under `skills/kw-*/SKILL.md`, agents under `agents/review/` and `agents/research/`)
- Plugin dev conventions: `plugins/compound-knowledge/AGENTS.md`

## Cursor Cloud specific instructions

- **No dependencies to install.** There is no `package.json`, lockfile, `requirements.txt`, `Makefile`, or `docker-compose`. The repo is pure markdown + JSON. The startup update script only warms the `npx` cache for the Claude Code CLI; nothing else needs installing.
- **"Running"/"testing" this plugin = validating and loading it with the Claude Code CLI**, run via `npx` (there is no `claude` binary on PATH; global `npm install -g` fails without root, so use `npx`):
  - Validate the marketplace manifest: `npx --yes @anthropic-ai/claude-code@latest plugin validate .`
  - Validate the plugin manifest: `npx --yes @anthropic-ai/claude-code@latest plugin validate ./plugins/compound-knowledge`
  - Load the plugin for one session + list its components (the closest thing to a "run"): `npx --yes @anthropic-ai/claude-code@latest --plugin-dir ./plugins/compound-knowledge plugin details compound-knowledge`
- **`plugin validate` and `plugin details` work fully offline** (no Anthropic API key or login needed). Actually *invoking* a `/kw:*` slash command against the model requires an authenticated Claude Code session (`ANTHROPIC_API_KEY` or `claude auth`), which is not configured in this environment — but that exercises the model, not the plugin's structure.
- **Known non-obvious caveat:** `plugin details` reports `Agents (0)` even though the plugin ships 5 agent files. Claude Code's component inventory scans `agents/*.md` at the top level, while this repo nests them under `agents/review/` and `agents/research/`. This is a pre-existing content layout; the 6 skills (the `/kw:*` commands) load correctly.
- The `plugin.json` root `CLAUDE.md` triggers a harmless validation warning ("not loaded as project context"); it is expected and does not fail validation.
- Per repo conventions (`plugins/compound-knowledge/AGENTS.md`), any change to plugin content must bump the version in `.claude-plugin/plugin.json`, update `CHANGELOG.md`, and update `README.md` component counts if they change.
