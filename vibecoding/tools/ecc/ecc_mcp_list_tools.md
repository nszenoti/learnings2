
Yes — but **not automatically enabled**.

When you install ECC via plugin, it brings configurations/references for several MCPs, including:

* **Playwright MCP**
* **Memory MCP**
* **GitHub MCP**
* **Context7 MCP**
* **Exa MCP**
* **Sequential Thinking MCP** ([GitHub][1])

The important part is this:

> Plugin installs intentionally do **not auto-enable** ECC's bundled MCP server definitions. You must enable/configure them yourself. ([GitHub][1])

So installing ECC ≠ suddenly having Playwright, Memory, Exa, etc. running.

Think of ECC as shipping the **recipes/configs** for those MCPs, not necessarily activating them.

You can inspect your actual active MCPs via:

```bash
/mcp
```

If you see Playwright, Memory, Exa, GitHub, etc. there, they're active.

If not, ECC is just sitting there providing skills/rules without those MCP servers running.

For your use case, I'd actually check `/mcp` before uninstalling ECC. You may discover the only reason you're benefiting from ECC is because it's conveniently managing/configuring MCPs like Playwright or Memory. If those MCPs aren't enabled, then ECC is mostly giving you skills, agents, hooks, and workflows rather than extra capabilities. ([GitHub][1])

[1]: https://github.com/affaan-m/ecc?utm_source=chatgpt.com "GitHub - affaan-m/ECC: The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond. · GitHub"
