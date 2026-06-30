
```
# Step 1 — install everything via plugin
/plugin marketplace add affaan-m/ECC
/plugin install ecc@ecc

# Step 2 — fix the rules gap
/configure-ecc
→ choose user-level for personal baseline
→ choose project-level inside team repos + commit to git
```

```
User-level   = common/     → your universal baseline
Project-level = language/  → only what that codebase needs
```

```
~/.claude/rules/ecc/common/ ← user-level, loads everywhere baseline rules, always relevant 

my-project/.claude/rules/ecc/typescript/ ← project-level, loads only here another-project/.claude/rules/ecc/python/ ← project-level, loads only here
```