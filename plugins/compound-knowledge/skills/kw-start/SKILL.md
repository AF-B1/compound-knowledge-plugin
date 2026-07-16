---
name: kw-start
description: Orient to Compound Knowledge — show the command menu and recommended loop order. Use when first installing the plugin, or when you need a reminder of which /kw-* skill to run next.
argument-hint: "[optional: what you're starting]"
---

# Start

Compound Knowledge gives you a knowledge-work loop that compounds: each cycle saves learnings that make the next one faster.

## Interaction method

If the user asks a clarifying question, use the platform's blocking question tool when available, otherwise a numbered list in chat. See `skills/_shared/interaction.md`.

## Command menu

| Skill | Purpose |
| --- | --- |
| `/kw-brainstorm` | Brain dump, pull references, find the shape |
| `/kw-plan` | Structure into an actionable plan |
| `/kw-confidence` | Gut-check what you know vs. don't (callable anytime) |
| `/kw-review` | Strategic alignment + data accuracy check |
| `/kw-work` | Execute the plan, produce deliverables |
| `/kw-compound` | Save learnings for next time |

## Recommended order

```text
/kw-brainstorm  -->  Brain dump, pull references, find the shape
/kw-plan        -->  Structure into an actionable plan
/kw-confidence  -->  Gut-check what you know vs. don't (callable at any point)
/kw-review      -->  Strategic alignment + data accuracy check
/kw-work        -->  Execute the plan, produce deliverables
/kw-compound    -->  Save learnings for next time
```

`/kw-confidence` can be called at any point in the loop — not only between plan and review.

## What to do next

1. If you have raw notes, a meeting dump, or a fuzzy problem — run `/kw-brainstorm`
2. If you already know the direction — run `/kw-plan`
3. If you have a finished draft to check — run `/kw-review`

This starter is static orientation. It does not inspect `plans/` or `docs/knowledge/` to choose your next step for you.
