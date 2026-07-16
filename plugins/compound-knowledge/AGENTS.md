# Compound Knowledge Plugin Development

## Plugin Structure

```
compound-knowledge/
├── AGENTS.md                        # Dev conventions (this file)
├── CLAUDE.md                        # Shim → @AGENTS.md
├── .claude-plugin/plugin.json       # Claude Code manifest
├── .cursor-plugin/plugin.json       # Cursor manifest
├── skills/                          # Workflow skills
│   ├── _shared/interaction.md       # Shared harness + context guidance
│   ├── kw-start/SKILL.md
│   ├── kw-brainstorm/SKILL.md
│   ├── kw-plan/SKILL.md
│   ├── kw-confidence/SKILL.md
│   ├── kw-review/SKILL.md
│   ├── kw-work/SKILL.md
│   └── kw-compound/SKILL.md
├── agents/                          # Task persona prompts
│   ├── review/
│   │   ├── strategic-alignment-reviewer.md
│   │   └── data-accuracy-reviewer.md
│   └── research/
│       ├── knowledge-base-researcher.md
│       ├── past-work-researcher.md
│       └── stale-knowledge-checker.md
├── README.md
├── CHANGELOG.md
├── PRIVACY.md
├── SECURITY.md
└── LICENSE
```

## Conventions

* Workflow skills live in `skills/{skill-name}/SKILL.md`

* Each skill has YAML frontmatter with `name:`, `description:`, and optionally `argument-hint:`

* Skills use hyphenated `kw-` names (e.g., `/kw-brainstorm`) for Cursor and Claude Code

* Skills that accept arguments include an XML capture tag after frontmatter (e.g., `<brain_dump> #$ARGUMENTS </brain_dump>`)

* Interactive questions use the multi-harness pattern in `skills/_shared/interaction.md` (blocking tool when available; numbered chat options otherwise)

* Review/research personas live under `agents/` and are dispatched as generic subagents seeded from those prompt files (resolve via `SKILL_DIR/../..`, not the user's project cwd — see `skills/_shared/interaction.md`)

* Project context loads from the user's `CLAUDE.md`, or when absent from `AGENTS.md` / project instructions for the same roles (conventions, data sources, business context)

## Versioning

Every change must update:

1. `.claude-plugin/plugin.json` version
2. `.cursor-plugin/plugin.json` version (keep in lockstep)
3. Root `.cursor-plugin/marketplace.json` metadata version when bumped
4. `CHANGELOG.md`
5. `README.md` component counts (if changed)

## Design Principles

* **Generic over specific.** No company-specific references in workflow skills. Project context comes from the user's project instruction files.

* **Opinionated but adaptable.** The workflows have strong defaults (Pyramid Principle, P1/P2/P3 severity) but adapt to whatever project they're installed in.

* **Local first.** `docs/knowledge/` is the primary knowledge store. External integrations (Notion, etc.) are optional and project-specific.

* **Progressive disclosure.** Start with the core workflows. Add skills and agents as patterns emerge.
