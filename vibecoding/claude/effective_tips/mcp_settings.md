
To disable specific servers at project level, create .claude/settings.json in
  the project:

  {
    "disabledMcpServers": ["mcp-atlassian"]
  }

  To disable plugin-provided MCPs (ecc, claude-mem, etc.) — no per-project
  override exists. Options:

  1. Disable the whole plugin at project level in .claude/settings.json:
  {
    "enabledPlugins": {
      "ecc@ecc": false,
      "claude-mem@thedotmack": false
    }
  }

  2. Or disable just specific ECC MCP tools via env var in project settings:
  {
    "env": {
      "ECC_DISABLED_HOOKS": "..."
    }
  }