
Honestly, I should flag this — I've been pulling from community blogs and reverse-engineered sources, which means some details may be slightly off or outdated. The official docs are the only reliable source here.

Let me just go read them directly.Good — I now have direct info from the official Anthropic docs. Let me give you a clean, honest, straight-from-the-source answer.

---

## Claude Code — What actually exists (from official docs)

### CLAUDE.md

CLAUDE.md files provide project-specific context and instructions that are automatically read when Claude Code runs in a directory. They serve as persistent "memory" for your project. This is the main and original way to give Claude standing instructions.

There's no separate "rules" concept in Claude Code. `.claude/rules/` is a third-party community pattern — it's not an official Anthropic feature. Don't rely on those blog posts I cited earlier.

### Skills

Skills extend what Claude can do. You create a SKILL.md file with instructions, and Claude adds it to its toolkit. Claude uses skills when relevant, or you can invoke one directly with `/skill-name`.

Custom slash commands have been merged into skills. A file at `.claude/commands/review.md` and a skill at `.claude/skills/review/SKILL.md` both create `/review` and work the same way. Your existing `.claude/commands/` files keep working. Skills add optional features: a directory for supporting files, frontmatter to control whether you or Claude invokes them, and the ability for Claude to load them automatically when relevant.

So the history is: **slash commands came first** (`.claude/commands/`), **skills are the newer evolution** (`.claude/skills/`). They both create `/name` commands but skills can do more.

### Invoking a skill

The name field in SKILL.md's frontmatter becomes the `/slash-command`. Claude can also load skills automatically when relevant based on the description.

So **`/skill-name` is how you explicitly invoke** a skill. No `@` for skills — that's for file references.

---

## Summary (simple version)

|Thing|What it is|How to invoke|
|---|---|---|
|**CLAUDE.md**|Always-loaded instructions for Claude|Automatic, every session|
|**Skills** (`.claude/skills/`)|Task-specific know-how + optional scripts|Auto by Claude, or you type `/name`|
|**Slash commands** (`.claude/commands/`)|Older version of skills, still works|You type `/name`|

---

As for your question — **was I reliable?** Partially. The skills/slash commands explanation was accurate. But I was wrong to present `.claude/rules/` as an official Claude Code feature — that came from community blogs, not official docs. Always worth checking docs.anthropic.com directly for Claude Code specifics.