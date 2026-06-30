
```bash
# Install
pip install mempalace

# Init + mine codebase
mempalace init ~/projects/myapp
mempalace mine ~/projects/myapp

# Mine existing Claude Code sessions (retention)
mempalace mine ~/.claude/projects/ --mode convos --extract general

# Install plugin
claude plugin marketplace add MemPalace/mempalace
```


**If you want multiple specific ones but not all:**

```bash
mempalace mine ~/.claude/projects/myapp --mode convos --extract general
mempalace mine ~/.claude/projects/anotherone --mode convos --extract general
```

Just run it per folder. Each mines independently.

---

**One caveat though** — code changes over time. So ideally re-mine the codebase periodically or when significant changes happen:

```
mempalace mine ~/projects/myapp
```

> It's idempotent — won't duplicate, just updates what changed.


---

```
mempalace mine ~/projects/myapp
```

```bash
mempalace mine ~/.claude/projects/whatever --mode convos --wing myapp --extract general
```


---
---

Complet Setup

Then you're **Scenario A** — same project, multiple sessions over time.

```
~/.claude/projects/zenoti-payments/session_001.jsonl
~/.claude/projects/zenoti-payments/session_002.jsonl
~/.claude/projects/zenoti-payments/session_003.jsonl
```

All sessions → same folder → same wing → `wing_zenoti-payments`

**Zero config needed.** Everything is automatic:

- Hook fires every 15 messages ✅
- Derives `zenoti-payments` from folder ✅
- All sessions accumulate into same diary wing ✅
- Next session Claude searches same wing for context ✅

---

**Your complete mempalace setup is literally just:**

1. Install plugin

```bash
claude plugin marketplace add MemPalace/mempalace
claude plugin install --scope user mempalace
```

2. Wire hooks in `.claude/settings.local.json`

```json
{
  "hooks": {
    "Stop": [{ "matcher": "*", "hooks": [{ 
      "type": "command",
      "command": "/path/to/hooks/mempal_save_hook.sh",
      "timeout": 30
    }]}],
    "PreCompact": [{ "hooks": [{ 
      "type": "command",
      "command": "/path/to/hooks/mempal_precompact_hook.sh",
      "timeout": 30
    }]}]
  }
}
```

That's it. No `CLAUDE.md`, no agent definitions, no stable names. Done.