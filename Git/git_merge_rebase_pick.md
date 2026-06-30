
```
git checkout branch2
git cherry-pick commit1..branch1
```

This:

- Stays on `branch2` ✅
- Copies commits from `commit1` to tip of `branch1` ✅
- Leaves `branch1` untouched ✅