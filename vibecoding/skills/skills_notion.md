
Ah, you mean **Claude's skills / MCP servers** — not soft skills. Good clarification.

Could you share the link or exact repo name you're referring to? I want to make sure I'm looking at the right thing before I guide you wrong.Got it — yes, you mean **Agent Skills** (`anthropics/skills` on GitHub). Let me clarify the full picture:

---

## What Skills Actually Are

A skill is simply a Markdown file (`SKILL.md`) telling the model how to do something, optionally accompanied by extra documents and pre-written scripts. Claude only loads a skill when it's relevant to the task — at session start it scans available skills and reads just the frontmatter (a few dozen tokens each), loading the full skill only when needed.

So yes — **they are not built-in by default.** You have to install/place them yourself (except the document ones like PDF/DOCX which Anthropic already ships in claude.ai).

---

## Where Skills Live (Claude Code)

```
~/.claude/skills/       ← global, available in all projects
.claude/skills/         ← project-level, committed to repo
```

A minimal skill looks like:

```markdown
---
name: flutter-clean-arch
description: |
  Guides Claude to scaffold Flutter features using Clean Architecture.
  Use when user asks to add a feature, screen, or module.
---

Always create domain layer first. Use fpdart Either for errors.
Never put logic in build() methods. Follow Riverpod codegen patterns...
```

---

## Cursor Equivalent

For Cursor, skills go in `.cursor/skills/` — the same `SKILL.md` format works because the Agent Skills spec is an open standard adopted cross-platform. So one skill folder can serve both tools.

---

## Key Distinction vs CLAUDE.md

||`CLAUDE.md`|`SKILL.md`|
|---|---|---|
|Purpose|Always-on project context|Loaded on-demand when relevant|
|Scope|This project|Reusable across projects|
|Location|Project root|`~/.claude/skills/` or `.claude/skills/`|
|Best for|Conventions, stack, do-nots|Repeatable specialized tasks|

Think of `CLAUDE.md` as your project onboarding doc, and skills as **reusable SOPs** — e.g. a `flutter-feature-scaffold` skill you drop into every Flutter project, or a `code-review` skill usable across all projects.

---

## Quick Start

```bash
# Install Anthropic's official skills into Claude Code
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills

# Or manually clone and place
git clone https://github.com/anthropics/skills
cp -r skills/flutter-whatever ~/.claude/skills/
```

Or if you want a massive community collection: `npx antigravity-awesome-skills --claude` installs 800+ community skills directly into your Claude Code skills directory.

---

Want me to write a production `SKILL.md` for the Flutter Clean Architecture workflow we outlined earlier? That way it's reusable across all your Flutter projects without re-explaining conventions every session.