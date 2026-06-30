
**Minimum setup for your Flutter project — no agents needed**

Just three things:

**1. Wire the hooks in `~/.claude/settings.json`:**

json

```json
{
  "hooks": {
    "Stop": [{
      "hooks": [{
        "type": "command",
        "command": "/path/to/mempalace/hooks/mempal_save_hook.sh"
      }]
    }],
    "PreCompact": [{
      "hooks": [{
        "type": "command",
        "command": "/path/to/mempalace/hooks/mempal_precompact_hook.sh"
      }]
    }]
  }
}
```

**2. Add to your `CLAUDE.md`:**

markdown

```markdown
## Memory
- Call mempalace_status on session start
- Use mempalace_search before answering about past work
- Save important decisions with mempalace_add_drawer
```

**3. That's it** — no agents, no wings setup, no diary config needed.