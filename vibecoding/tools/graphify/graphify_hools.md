Read-only answer from hook source already pulled earlier.

**Both hooks call internal Python function, not CLI:**

```python
from graphify.watch import _rebuild_code
_rebuild_code(Path('.'), force=_force)
```

Equivalent to `graphify update .` (CLI is thin wrapper). AST-only, no LLM cost.

**Differences between the two hooks:**

|Hook|Trigger|Pre-check|Rebuild call|
|---|---|---|---|
|`post-commit`|After commit|Reads `git diff HEAD~1 HEAD` → exits if no files changed|`_rebuild_code(Path('.'))`|
|`post-checkout`|Branch switch only (`$3 == 1`)|Exits if `graphify-out/` missing|`_rebuild_code(Path('.'))`|

Note: post-commit _gates_ on changed-file count via `GRAPHIFY_CHANGED` env var (early exit if empty), but the actual rebuild call passes only `Path('.')` — `_rebuild_code` re-discovers files itself from cwd. Changed list is just a skip-gate, not a scope filter.

**Implications for your scoping problem:**
- Both hooks always scan cwd = git repo root.
- No `--path` or scope flag passed.
- Patching = either (a) `cd subdir` before call, or (b) filter `CHANGED` so empty → early exit when commit doesn't touch HyperConnect/.

Combine both for clean behavior: filter CHANGED + cd. That's what patch A does.