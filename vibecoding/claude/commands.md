
You're thinking of **custom slash commands**.

---

## Claude Code — Custom Slash Commands

Save a markdown file in `.claude/commands/`:

```
.claude/commands/feature.md
.claude/commands/review.md
.claude/commands/test.md
```

Then use it as:

```
/feature
/review
/test
```

**Example — `.claude/commands/feature.md`:**

```markdown
Use the flutter-clean-arch skill.
Follow the 10-step execution order.
Feature to build: $ARGUMENTS
```

Then invoke as:

```
/feature notifications — user can mark as read
```

`$ARGUMENTS` captures everything after the command name.

---

## Cursor — Custom Slash Commands

Same idea, lives in `.cursor/commands/`:

```
.cursor/commands/feature.md
.cursor/commands/review.md
```

Invoked the same way:

```
/feature
/review
```

---

## Global vs Project Commands

|Scope|Claude Code|Cursor|
|---|---|---|
|Project only|`.claude/commands/`|`.cursor/commands/`|
|Global (all projects)|`~/.claude/commands/`|Not supported|

---

So the full picture for Claude Code is now:

```
CLAUDE.md          → always-on project context
~/.claude/skills/  → reusable cross-project behaviour
.claude/skills/    → project-specific behaviour  
~/.claude/commands/→ reusable slash commands
.claude/commands/  → project slash commands
```

Want me to write a few ready-to-use commands for the Flutter workflow (`/feature`, `/review`, `/test`)?