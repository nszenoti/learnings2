
ref: https://chatgpt.com/c/6a2fe4e8-5c08-83ee-8798-96ae56147b7e

No guessing now—official docs answer this.

### Ideal / Supported Way

**Project-specific MCPs → `.mcp.json`**

```text
my-project/
├── .mcp.json
└── .claude/
    └── settings.json
```

Claude officially stores **project-scoped MCP servers** in `.mcp.json`. ([Claude Code](https://code.claude.com/docs/en/mcp?utm_source=chatgpt.com "Connect Claude Code to tools via MCP - Claude Code Docs"))

### User-specific MCPs

```text
~/.claude.json
```

Claude officially stores **user/local-scoped MCP servers** in `~/.claude.json`. ([Claude Code](https://code.claude.com/docs/en/mcp?utm_source=chatgpt.com "Connect Claude Code to tools via MCP - Claude Code Docs"))

### What about per-project enable/disable?

Officially documented settings are:

```json
{
  "enabledMcpjsonServers": ["github", "memory"],
  "disabledMcpjsonServers": ["filesystem"]
}
```

and these belong in project settings files such as:

```text
.claude/settings.json
```

or

```text
.claude/settings.local.json
```

They operate on servers coming from `.mcp.json`. ([Claude Code](https://code.claude.com/docs/en/settings?utm_source=chatgpt.com "Claude Code settings - Claude Code Docs"))

---

### So does `disabledMcpServers` officially exist?

I could **not find it in official Claude docs**.

Official docs mention:

- `enabledMcpjsonServers` ✅
    
- `disabledMcpjsonServers` ✅
    

but not `disabledMcpServers`. ([Claude Code](https://code.claude.com/docs/en/settings?utm_source=chatgpt.com "Claude Code settings - Claude Code Docs"))

---

### My recommendation

If you're starting today:

```text
User scope (~/.claude.json)
- github
- filesystem

Project scope (.mcp.json)
- postgres
- aws
- context7
```

Then control project MCPs through:

```text
.claude/settings.json
```

using:

```json
{
  "enabledMcpjsonServers": [...]
}
```

That's the officially documented path. ([Claude Code](https://code.claude.com/docs/en/settings?utm_source=chatgpt.com "Claude Code settings - Claude Code Docs"))

So between the two approaches you proposed:

```text
~/.claude.json project registry
vs
project .claude/settings.json
```

**The officially supported/project-centric approach is `.mcp.json` + `.claude/settings.json`.** The `disabledMcpServers` story appears to come from ECC/community discussions rather than current official Claude Code documentation. ([Claude Code](https://code.claude.com/docs/en/settings?utm_source=chatgpt.com "Claude Code settings - Claude Code Docs"))
