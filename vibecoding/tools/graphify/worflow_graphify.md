
**One-time setup (you only)**

```sh
pip install graphifyy

cd /Users/nipunshah/Code/zenoti/temp2/hyperconnect/HyperConnect
graphify .                    # full build — LLM cost, takes minutes
```

Generates `graphify-out/` with `graph.json`, `GRAPH_REPORT.md`, `wiki/`, `graph.html`.

---

**Project Claude config (commit once)**

`.claude/settings.json` already has PreToolUse hook. Commit it:

```sh
git add .claude/settings.json
git commit -m "chore(claude): graphify PreToolUse hook"
```

**Role of hook:** Before every Claude search (`grep`/`find`/`rg`), automatically reminds Claude "graph exists → check it first." Passive nudge, no blocking.

---

**Daily / twice-daily refresh (you only)**

```sh
cd /Users/nipunshah/Code/zenoti/temp2/hyperconnect/HyperConnect
graphify update .             # AST-only, free, seconds
```

No quality loss vs per-commit update. Just run before querying.

---

**Weekly (or after big refactor)**

```sh
graphify .                    # refresh LLM semantic layer, costs $$
```

**Querying (any time, always fresh after update)**

```sh
graphify query "how does auth work"
graphify path "LoginPage" "AuthService"
graphify explain "TokenRefreshHandler"
```

Or ask Claude normally — hook ensures Claude checks graph before grepping.

**Flow diagram:**

```
Edit code
    ↓
End of day: graphify update .
    ↓
Ask Claude question
    ↓
Claude about to grep → PreToolUse hook fires
    ↓
Hook injects: "graph exists, read GRAPH_REPORT.md first"
    ↓
Claude reads graph → answers with full context
    ↓
Weekly: graphify . (full refresh)
```

**What NOT to do:**

- Don't commit `graphify-out/` — add to `.gitignore`
- Don't install git hook (`graphify hook uninstall` if still active) — manual update is cleaner for scoped monorepo
- Don't run `graphify .` daily — wasteful, LLM cost, `update` covers it

---

**For you (maintainer):**

```
1. graphify .           → one-time setup
2. graphify update .    → daily/twice-daily
3. graphify .           → weekly (refresh semantic layer)
```

Commit `.claude/settings.json`. Gitignore `graphify-out/`.

---

**For teammates (no graphify needed):**

Just use Claude normally. `.claude/settings.json` hook auto-activates — Claude checks graph before searching files.

Only requirement: pull latest (so they get `.claude/settings.json`). That's it.

---

**You (maintainer) — builds graph:**

```
graphify .              → reads all code → writes graphify-out/
graphify update .       → daily → updates graphify-out/
```

`graphify-out/` = prebuilt knowledge. Static files. No server running.

**Git — shares config:**

```
.claude/settings.json   → committed → teammates get hook automatically
graphify-out/           → gitignored → stays local on your machine
```

**Teammate opens Claude Code — asks question:**

```
Teammate: "how does payment work?"
         ↓
Claude about to grep payment across all files
         ↓
PreToolUse hook fires (from .claude/settings.json)
         ↓
Hook checks: does graphify-out/graph.json exist?
         ↓
YES (your machine) → injects "graph exists, read GRAPH_REPORT.md first"
NO (teammate)      → hook silent, Claude grepping as normal
         ↓
Your machine: Claude reads graph → rich answer
Teammate:     Claude grepping raw files → still works, just slower/s
```

**Summary of each piece's role:**

| Piece                   | Role                                                    |
| ----------------------- | ------------------------------------------------------- |
| `graphify .`            | Builds the brain (one-time)                             |
| `graphify update .`     | Keeps brain fresh (daily)                               |
| `graphify-out/`         | The brain — static files Claude reads                   |
| `.claude/settings.json` | Tells Claude brain exists before every search           |
| PreToolUse hook         | Interceptor — fires before grep, points Claude to brain |
| Git                     | Shares hook config, NOT the brain                       |