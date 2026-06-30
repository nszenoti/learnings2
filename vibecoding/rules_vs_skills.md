
Yes, they are different. This confused you because the naming is inconsistent across tools. Let me clear it up once and for all.

---

## The Core Difference

| | Rules | Skills |
|---|---|---|
| **What it is** | Constraints on *how to behave* | Instructions on *how to do a task* |
| **Loaded** | Always or automatically | On-demand, only when relevant |
| **Analogy** | Company policy | SOP / playbook |
| **Format** | `.mdc` in Cursor, `CLAUDE.md` in Claude Code | `SKILL.md` in both |

A simple test: if the instruction tells the agent *how to behave*, it's a rule. If it tells the agent *how to do something*, it's a skill.

---

## Concrete Examples

**Rule** — always-on behaviour:
```
Always use Either<Failure, T> for error handling.
Never use print() in production code.
Always run dart analyze after edits.
```

**Skill** — step-by-step task playbook:
```
When scaffolding a Flutter feature:
1. Create domain layer first
2. Then data layer
3. Run build_runner
4. Write tests before UI...
```

---

## How They Map Across Tools

| Concept | Claude Code | Cursor |
|---|---|---|
| Rules | `CLAUDE.md` | `.cursor/rules/*.mdc` |
| Skills | `.claude/skills/*/SKILL.md` | `.cursor/skills/*/SKILL.md` |
| Commands | `.claude/commands/*.md` → `/cmd` | `.cursor/commands/*.md` → `/cmd` |

---

## The Naming Confusion

The reason you're confused is fair — Cursor **overloaded the word "rules"** to mean everything for a long time. People used `.cursor/rules/*.mdc` files for both behaviour constraints *and* task playbooks, because skills didn't exist yet. Now that skills exist as a proper concept, the distinction is:

```
Rules   = who the agent is
Skills  = what the agent can do
Commands = shortcuts to trigger either
```

Think of it this way — if you want Claude to stop doing something annoying, that's a rule. If you only want a checklist when you're deploying, that's a skill.

---

## For Your Flutter Project Specifically

```
CLAUDE.md / .cursor/rules/main.mdc
  → "never use setState, always use Riverpod,
     no hardcoded colors, run dart analyze after edits"

.claude/skills/flutter-clean-arch/SKILL.md
  → "here's the 10-step process to scaffold a feature"

.claude/commands/feature.md  →  /feature
  → "use flutter-clean-arch skill, build: $ARGUMENTS"
```

Rules run silently in the background all the time. Skills get loaded when the task needs them. Commands are just convenient shortcuts to kick things off.