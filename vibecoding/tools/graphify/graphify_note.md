
Graphify section written to CLAUDE.md and PreToolUse hook registered in .claude/settings.json. Graph
will auto-check on codebase questions.

---

```
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "flutter_app/**",
        "command": "cd flutter_app && graphify update ."
      }
    ]
  }
}
```


---

es. Three working approaches, ranked:

## 1. Patch git hooks (recommended — covers all commit sources)

Edit `/Users/nipunshah/Code/zenoti/temp2/hyperconnect/.git/hooks/post-commit`:

After line `CHANGED=$(git diff --name-only HEAD~1 HEAD ...)` add:

```sh
SCOPE="HyperConnect"
CHANGED=$(printf '%s\n' "$CHANGED" | grep "^${SCOPE}/" | sed "s|^${SCOPE}/||")
if [ -z "$CHANGED" ]; then exit 0; fi
cd "$SCOPE" || exit 0
```

Same `cd HyperConnect` line in `post-checkout` (no diff filter — branch switch always rebuilds).

Effect: hook ignores commits touching only `Voice/`, `packages/`, etc. Rebuild runs inside `HyperConnect/`, writes `HyperConnect/graphify-out/`.

## 2. Disable git hook, run manually / via Claude PostToolUse

```sh
graphify hook uninstall
```

Then either:

- Manual: `cd HyperConnect && graphify update .` after edits.
- Claude hook (from prior msg) — only catches Claude edits, misses terminal commits.

## 3. Make HyperConnect own git boundary

```sh
cd HyperConnect
git init  # nested repo
graphify hook install
```

Parent monorepo still tracks `HyperConnect/` as plain dir. Inner `.git` gives graphify its own scope. Risky — confuses tooling, breaks monorepo single-history. Skip unless you really want it.

---

**Cleanup before patching:**

```sh
cd /Users/nipunshah/Code/zenoti/temp2/hyperconnect
rm -rf graphify-out  # parent-level artifacts
echo "graphify-out/" >> .gitignore  # prevent re-leak at root
git add .gitignore && git commit -m "chore: gitignore root graphify-out"
```

Want me to apply patch A now? Confirm `HyperConnect` is correct scope folder name.


---

## Manual flow.

**Standard cycle:**

|When|Command|Cost|What|
|---|---|---|---|
|One-time setup|`graphify .`|LLM $$|Full pipeline: AST + semantic LLM extraction + clustering + viz|
|Each code change|`graphify update .`|Free|Re-extract AST for new/changed files, update graph.json|
|After big refactor (optional)|`graphify .` again|LLM $$|Refresh semantic edges (AST stays correct via update, but INFERRED/semantic edges drift)|

---

**Other useful commands:**

|Command|Use|
|---|---|
|`graphify . --update`|Same as `graphify update .` — flag form|
|`graphify update . --force`|Overwrite graph even if rebuild has fewer nodes (after deletions)|
|`graphify . --cluster-only`|Re-run community detection on existing graph, no extraction|
|`graphify . --watch`|Daemon: auto-rebuild on file save (AST-only, equivalent to update on every save)|
|`graphify check-update .`|CI/cron: prints if semantic re-extraction recommended|
|`graphify add <url>`|Pull external doc into graph|
|`graphify query "..."`|Query graph (BFS)|
|`graphify path "A" "B"`|Shortest path between nodes|
|`graphify explain "X"`|Plain-language node explanation|

**Practical loop:**

```sh
graphify .              # day 0
# ...edit code...
graphify update .       # daily, after commits
graphify update .       # daily
graphify .              # weekly/biweekly — refresh semantic layer
```

Hook auto-runs `graphify update .` equivalent post-commit/checkout, so manual `update` only needed if you skipped hook or want pre-commit refresh.

`--watch` replaces both — runs continuously. Heavier on disk I/O, useful during active dev sprints.