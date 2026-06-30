
Exactly! That's a great way to think about it.

A plugin is a bundle of Claude Code extensions — skills, MCP servers, commands, hooks, or agents — packaged as one installable unit. A skill is a single instruction set; a plugin bundles multiple skills, MCP servers, or commands together.

Think of it like this:

```
Plugin (the wrapper/package)
├── skills/       → what Claude knows how to do
├── agents/       → specialized subagents
├── commands/     → slash commands (/my-command)
├── hooks/        → event triggers (pre/post tool use)
└── .mcp.json     → MCP server config (external tools)
```

The easiest way to think about Claude Code plugins is as **distribution units**. Instead of asking teammates to manually copy a skill, add a subagent file, wire up a hook, and paste an MCP config, you ship one plugin that bundles all those pieces together.

So the key distinction is:

- **MCP server** → just connects Claude to an external tool/service
- **Skill** → just teaches Claude a specific task/workflow
- **Plugin** → can contain _any or all_ of the above in one installable package

That's why the `mcp` label matters — it tells you "this plugin happens to also include an MCP server inside it", not just skills or commands.

---

# Disable Plugin Per Project

Yes! Both can be controlled per project. Let me search for the exact mechanics.Yes, you can control both — but with some nuance. Here's the full picture:

---

## Plugins — per project ✅

To disable a plugin per project, edit your project's `settings.json` and set the plugin name to `false`:

```json
{
  "plugin-name": false
}
```

Or use the CLI:

```bash
/plugin disable my-plugin
```

---

## MCP Servers — scoped by level ✅

MCP servers have three configuration scopes:

- **User-level** → available across all projects (`~/.config/claude-code/`)
- **Project-level** → via `.mcp.json` in the project directory
- **Local-level** → current directory only

So to have an MCP only for one project, put it in that project's `.mcp.json`. To disable a user-level MCP for a specific project, you'd remove or not reference it in that project's config.

---

## The current limitation ⚠️

There's currently no clean way to enable or disable specific MCP tools from _within_ Claude Code on a per-project basis if they're set globally — global MCP servers bleed into all projects even if a project-scoped config tries to override them.

This is a known open feature request: allowing persistent per-project enable/disable preferences for user-level MCP servers via the `/mcp` command.

---

**TL;DR:**

| What                    | Per-project control?                         |
| ----------------------- | -------------------------------------------- |
| Plugin enable/disable   | ✅ Yes, via settings.json or CLI              |
| Project-scoped MCP      | ✅ Yes, via `.mcp.json` in project root       |
| User-level MCP (global) | ⚠️ Limited — no clean per-project toggle yet |