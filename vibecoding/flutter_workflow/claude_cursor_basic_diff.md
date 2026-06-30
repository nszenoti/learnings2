No worries, let me clear this up properly.Okay, now I have the full picture. Let me lay it out clearly — you were mixing up two different things:

---

## The Full Map — Cursor vs Claude Code

| | Claude Code | Cursor |
|---|---|---|
| Always-on context | `CLAUDE.md` | `.cursor/rules/*.mdc` |
| On-demand reusable behaviour | `.claude/skills/` (auto-detected) | `.cursor/skills/` (auto-detected) |
| Slash commands | `.claude/commands/feature.md` → `/feature` | `.cursor/commands/feature.md` → `/feature` |
| Pin a file in prompt | just say "read this file" | `@filename` |
| Search whole codebase | Claude navigates itself | `@codebase` |
| External docs | not built-in | `@docs <url>` |
| Web search | not built-in | `@web` |
| Notepad (reusable snippets) | no equivalent | `@Notepad` |

---

## The `@` in Cursor — What It Actually Is

`@` in Cursor is purely a **context injection** tool. It's not for invoking rules or skills by name. It's for telling Cursor *what to look at* before answering:

```
@auth_screen.dart  review this for security issues
@codebase          how is error handling done across the repo?
@docs https://riverpod.dev  update this to new API
```

When you type `/` in Cursor's chat input, the IDE surfaces every command from your project and global library so you can insert the prompt instantly. That's the `/` system — separate from `@`.

---

## So the thing you were trying to remember — `/custom-name` — exists in both tools identically:

```
Claude Code → .claude/commands/feature.md   → /feature
Cursor      → .cursor/commands/feature.md   → /feature
```

Slash commands are different from rules — rules get appended automatically, but slash commands are your prompt, so the LLM follows them more closely. You can also pass arguments to them.

---

## One Key Cursor Gotcha Worth Knowing

After a few messages, rules tend to get ignored — likely due to Cursor's context window optimization where recency wins. You have to periodically remind the agent to re-read the rules, or explicitly say "remember the rules" mid-conversation. Claude Code doesn't have this problem to the same degree because of how skills load.

---

Short answer: **`@` = context pinning in Cursor only. `/command` = slash commands, exists in both tools the same way.**