# Graphify + Claude Code — Complete Cheatsheet

---

## Legend
- `[one-time]` — run once globally
- `[per project]` — run once inside each project root
- `[free]` — zero API cost, no Claude usage
- `[costs tokens]` — uses LLM / Claude API
- `[auto]` — happens automatically, no action needed
- `[manual]` — only when you need it

---

## Phase 1 — Install (global, one-time)

```bash
# Recommended — auto-adds graphify to PATH
uv tool install graphifyy        # [one-time] [free]

# Alternatives
pipx install graphifyy           # [one-time] [free]
pip install graphifyy            # [one-time] [free] — may need PATH fix on mac/linux
```

> **Note:** PyPI package is `graphifyy` (double-y). The CLI command is still `graphify`.

---

## Phase 2 — Register Skill with Claude Code (global, one-time)

```bash
graphify install                 # [one-time] [free]
```

Copies skill manifest to `~/.claude/skills/` — enables the `/graphify` trigger inside Claude Code.

---

## Phase 3 — Per-Project Setup (run once inside each project root)

```bash
cd your-project/

graphify claude install          # [per project] [free]
# → writes CLAUDE.md section telling Claude to read GRAPH_REPORT.md
# → installs PreToolUse hook in settings.json (fires before every Glob/Grep)

graphify hook install            # [per project] [free]
# → installs git post-commit + post-checkout hooks
# → auto-rebuilds graph on every commit and branch switch
# → git returns in ~100ms (hook detaches via nohup, non-blocking)
# → rebuild log at ~/.cache/graphify-rebuild.log
```

---

## Phase 4 — First Graph Build (one-time per project, costs tokens)

```bash
/graphify .                      # [one-time] [costs tokens]
# → full build: graph.json + GRAPH_REPORT.md + graph.html

/graphify . --no-viz             # skip graph.html, faster (just report + json)
/graphify . --wiki               # also build markdown wiki per community
```

**Output files created in `graphify-out/`:**
```
graphify-out/
├── graph.json          ← full graph, query anytime
├── GRAPH_REPORT.md     ← god nodes, surprising connections, suggested questions
├── graph.html          ← interactive — click nodes, filter, search
└── cache/              ← SHA256 cache — re-runs only process changed files
```

---

## Day-to-Day — Code Changes

> If `graphify hook install` was run — **do nothing**. Every `git commit` auto-rebuilds.

```bash
# Manual alternatives (if you didn't install hook, or want on-demand)
graphify update ./src            # [free] incremental rebuild — only changed files
graphify watch ./src             # [free] background mode — rebuilds on every file save
graphify check-update ./src      # [free] check what's stale without rebuilding
```

---

## Day-to-Day — Docs / Markdown / Images Changed

> Only run when `.md`, PDFs, or images actually change. This uses the LLM.

```bash
/graphify --update               # [costs tokens] re-extracts semantic nodes for changed docs only
```

---

## Day-to-Day — Querying the Graph

```bash
/graphify query "how does auth work"            # [free] semantic search
/graphify query "show the cubit flow" --dfs     # [free] depth-first trace
/graphify query "..." --budget 1500             # [free] cap tokens returned
/graphify path "UserRepo" "DatabasePool"        # [free] exact hop-by-hop path
/graphify explain "CubitName"                   # [free] everything known about a node

# Same commands work from terminal (no Claude needed)
graphify query "what connects auth to the database?"
```

---

## Summary — What Costs Tokens vs What's Free

| Action | Cost |
|---|---|
| `graphify install` | Free |
| `graphify claude install` | Free |
| `graphify hook install` | Free |
| `/graphify .` (first build, code files) | Free — AST via tree-sitter |
| `/graphify .` (first build, docs/images) | **Costs tokens** |
| Git hook rebuild after commit | Free — AST only |
| `graphify update ./src` | Free |
| `/graphify --update` (docs changed) | **Costs tokens** |
| `/graphify query`, `path`, `explain` | Free |

---

## .gitignore — What to Commit vs Ignore

```gitignore
# Always ignore these
graphify-out/manifest.json    # mtime-based, breaks after git clone
graphify-out/cost.json        # local token tracking only

# Optional — ignore to keep repo small, commit for shared cache speed
graphify-out/cache/
```

**Commit these** (so teammates get the graph on pull):
- `graphify-out/graph.json`
- `graphify-out/GRAPH_REPORT.md`
- `graphify-out/graph.html`

---

## .graphifyignore — Exclude from Graph

Create `.graphifyignore` in your project root (same syntax as `.gitignore`):

```
CLAUDE.md            # instruction file, not codebase knowledge
AGENTS.md
build/
.dart_tool/
*.generated.dart
node_modules/
dist/
```

---

## Hook Management

```bash
graphify hook status             # check if hooks are installed
graphify hook uninstall          # remove post-commit + post-checkout hooks
graphify claude uninstall        # remove CLAUDE.md section + PreToolUse hook
```

---

## Upgrade

```bash
pip install --upgrade graphifyy
# or
uv tool upgrade graphifyy
```

---

## The One Rule to Remember

| You changed | Action |
|---|---|
| Any code file (`.dart`, `.py`, etc.) | Nothing — hook auto-rebuilds on commit |
| Docs / markdown / images | Run `/graphify --update` manually |
| Both code + docs | Hook handles code, you run `--update` for docs |

---

## Full Setup Order (Copy-Paste)

```bash
# 1. Install
uv tool install graphifyy

# 2. Register skill globally
graphify install

# 3. Per-project (run from project root)
cd your-project/
graphify claude install
graphify hook install

# 4. Build first graph
/graphify .

# 5. Commit graph outputs
git add graphify-out/graph.json graphify-out/GRAPH_REPORT.md graphify-out/graph.html
git commit -m "chore: add graphify knowledge graph"
```

---

*Reference: [github.com/safishamsi/graphify](https://github.com/safishamsi/graphify)*