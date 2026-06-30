
Claude Code loads in this order:

```
~/.claude/CLAUDE.md          ← your global user config
    +
<repo>/.claude/rules/        ← project-level rules (always loaded)
    +
<repo>/CLAUDE.md             ← project memory
    +
--system-prompt "..."        ← your alias overlay (mode-specific)
```


The difference is instruction hierarchy. System prompt content has higher authority than user messages, which have higher authority than tool results. For most day-to-day work this is marginal. But for things like strict behavioral rules, project-specific constraints, or context you absolutely need Claude to prioritize - system prompt injection ensures it's weighted appropriately.

```
System Prompt  →  highest authority
User Messages  →  mid authority  
Tool Results   →  lowest authority
```