
Now I have the full picture directly from their site. Here's the clear answer:

---

## For CMEM Cloud — do you need to add MCP manually?

**Yes, but it's just one paste, one time.**

Here's exactly how it flows:

**Step 1 — Install the local engine** (claude-mem) No MCP needed yet. Just run:

```
npx claude-mem@latest install
```

or in Claude Code: `/plugin marketplace add thedotmack/claude-mem`

**Step 2 — Memory captures automatically** Your agent starts writing structured observations in the background. No prompting needed.

**Step 3 — Join waitlist → get your private MCP link** Once your early access invite lands, CMEM Cloud gives you a private URL like:

```
https://mcp.cmem.ai/u/9f3a2c7e-d41b
```

**Step 4 — Paste that one URL into any agent you use** In `claude_desktop_config.json`, Cursor, Windsurf, Codex, etc. — it looks like:

```json
"cmem": { "url": "https://mcp.cmem.ai/u/9f3a2c7e" }
```

That's the **only manual step**. After that, all your agents on all machines automatically share the same memory — no extra config per agent, per machine, or per project.

---

**TL;DR:** The cloud sync is automatic once you paste your private MCP URL once. You're not setting up MCP servers yourself — cmem _is_ the MCP server, hosted by them. Currently free, but still on a waitlist for early access.