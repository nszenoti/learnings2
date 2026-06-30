```
let say if I wanna keep something like before create or editing any new widget check if it exists somewhere and can be reused by upliffting that widget try first to check this and then take decision for our flutter project

where does such instructuin or guideline go in guideline .md or skills or claude md file whats adequete place ?
```

Great real-world example. Let me break down exactly where this belongs:

---

## What This Instruction Actually Is

It's a **behavioral rule** — something Claude should _automatically do before every widget creation/edit_, not something you'll invoke manually or a human reads for reference.

That characteristic alone tells you the answer.

---

## The Right Place: `CLAUDE.md`

Specifically your **project-level** `CLAUDE.md` — because:

- It needs to trigger **every time**, not on-demand
- It's a **decision gate** before action, not a how-to guide
- It's short, high-signal, always relevant to this project
- You never want Claude to skip this check

```markdown
## Widget Development Rules
Before creating or editing any widget:
1. Search the codebase for similar existing widgets (`lib/widgets/`, `lib/core/components/`)
2. If a close match exists, prefer uplifting/extending it over creating new
3. Only create a new widget if no reusable option exists — briefly state why
```

---

## Why Not the Others

|Option|Why it doesn't fit|
|---|---|
|`docs/guidelines.md`|Humans read this, Claude doesn't auto-follow it|
|`skills/code-helpers/SKILL.md`|Skills are on-demand — Claude might not load it before a quick widget edit|
|`~/.claude/skills/`|Personal/global — your team won't get this rule|

---

## The Mental Model

Think of it this way:

> **"Should Claude always do this, or only when asked?"**

- **Always** → `CLAUDE.md`
- **When doing a specific task** → `SKILL.md`
- **For humans to reference** → `docs/`

Your widget reuse rule is a _always check first_ gate — that's `CLAUDE.md` territory, no question.

---

## One Caveat

Keep `CLAUDE.md` lean — it's loaded every single turn and costs tokens each time. So write the rule **concisely** (like the example above), and if you ever need deeper detail like folder structure, naming conventions for uplifted widgets, etc., put that in `docs/widget-guidelines.md` and reference it from `CLAUDE.md`:

```markdown
## Widget Development Rules
Before creating or editing any widget, check for reusable existing widgets first.
See `docs/widget-guidelines.md` for full conventions.
```

Short rule in `CLAUDE.md`, full detail in `docs/` — best of both worlds.