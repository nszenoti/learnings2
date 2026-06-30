
Great question — let me clear up the confusion directly.

---

## MCP Servers

When you run something like:

```
claude mcp add github -- npx -y @modelcontextprotocol/server-github
```

The `-y` flag means "auto-install if not cached." npx downloads and caches it the first time. But the **registration** (telling Claude Code "this MCP exists") is what matters. You do that once with `claude mcp add` and it saves to your config file (`~/.claude/claude.json` for user-level, or `.claude/settings.json` for project-level).

So after that one-time setup:

- You don't run npx manually again
- Claude Code starts the MCP server automatically each session
- Think of it like adding a VS Code extension — install once, always there

If you used `-s user` flag, it's global across all your projects. Without it, it's project-specific.

---

## Skills

Skills are just **folders with a markdown file** sitting on your filesystem. That's literally it.

```
~/.claude/skills/
└── tdd/
    └── SKILL.md
```

You "install" a skill by cloning or copying that folder to `~/.claude/skills/` (global) or `.claude/skills/` inside your project. No npm, no install command, no package manager. Just a folder.

So from those GitHub repos like `awesome-claude-skills` — you clone the repo, then copy the skill folders you want into your `~/.claude/skills/` directory. Done. Claude Code scans that folder automatically.

---

## The Key Mental Model

- **MCP** = a running process/server that Claude talks to. Registered once, auto-started each session.
- **Skill** = a text file with instructions. Claude reads it when relevant. No running process.
- **CLAUDE.md** = a plain text file in your project root. Claude reads it at the start of every session like a briefing doc.

None of them require you to "add" anything per session. The confusion usually comes from people conflating the one-time registration step with something that needs to repeat.