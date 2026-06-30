
Here's a quick reference for all the ways to pick/reference commits:

## Commit Reference Cheatsheet

### Single Commit Pointers

```bash
HEAD          # current commit
HEAD^         # 1 parent back
HEAD^^        # 2 parents back
HEAD~3        # 3 parents back (same as ^^^)
abc123^       # parent of specific commit
abc123~2      # 2 before specific commit
```

---

### Ranges

```bash
A..B          # commits in B but NOT in A (exclusive A, inclusive B)
A^..B         # includes A as well (since A^ is before A)
A...B         # commits reachable from either, but not both (symmetric)
```

---

### Cherry Pick Variants

```bash
# single commit
git cherry-pick abc123

# multiple specific commits
git cherry-pick abc123 def456 ghi789

# range (exclusive start)
git cherry-pick A..B

# range (inclusive start)
git cherry-pick A^..B

# pick but dont commit yet, just stage
git cherry-pick abc123 --no-commit
```

---

### Rebase Variants

```bash
# move all commits after A onto t2
git rebase --onto t2 A branch1

# simple rebase (puts branch1 on top of t2)
git rebase t2

# interactive, lets you pick/squash/reorder
git rebase -i HEAD~3
```

---

### Quick Diff Summary

| Syntax             | Meaning                      |
| ------------------ | ---------------------------- |
| `^`                | one commit before            |
| `~N`               | N commits before             |
| `A..B`             | from A(excl) to B(incl)      |
| `A^..B`            | from A(incl) to B(incl)      |
| `cherry-pick A..B` | copy range to current branch |
| `rebase --onto`    | replant whole branch         |
| `rebase -i`        | interactive, full control    |