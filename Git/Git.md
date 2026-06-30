https://www.kimi.com/chat/19bb602e-e832-87cd-8000-09fe14dbcf49
# 🎯 Git Essential Cheatsheet: From Basics to Pro

**Your all-in-one mindmap for daily Git operations—no GUI client needed.**

---

## 1️⃣ Setup & First Steps

| Command | Description | When to Use |
|---------|-------------|-------------|
| `git config --global user.name "Your Name"` | Set your identity for all repos | **Do this once** on a new machine |
| `git config --global user.email "you@example.com"` | Set your commit email | **Do this once** (use your GitHub email) |
| `git config --global core.editor "code --wait"` | Set your preferred text editor | Optional but recommended |
| `git config --list` | View all your Git settings | When you forget what's configured |

---

## 2️⃣ Repository Basics

| Command | Description | Pro Tip |
|---------|-------------|---------|
| `git init` | Create a new Git repository in current folder | For new projects |
| `git clone <url>` | Copy a remote repo to your machine | **Most common starting point** for existing projects |
| `git status` | **See what's happening** - changed files, untracked files, staged files | **Run this every time** before doing anything else |

---

## 3️⃣ Daily Workflow: The Core Cycle

### Stage Changes
| Command | Description | Use Case |
|---------|-------------|----------|
| `git add <file>` | Stage a specific file | When you want precise control |
| `git add .` | Stage ALL changes (new, modified, deleted) | **Fastest for most cases** |
| `git add -u` | Stage only **updated** files (no new files) | When you don't want to commit new files yet |
| `git add -p` | Stage changes **interactively** (hunk by hunk) | For reviewing each change before staging |

### Commit
| Command | Description | Best Practice |
|---------|-------------|---------------|
| `git commit -m "message"` | Commit staged changes with message | Keep messages clear and descriptive |
| `git commit -am "message"` | **Skip staging** - commits all tracked file changes | **Fast** but risky (bypasses review) |
| `git commit --amend` | **Fix last commit** (add forgotten changes or edit message) | When you made a mistake in the last commit |

### Sync with Remote
| Command | Description | When to Use |
|---------|-------------|-------------|
| `git fetch` | Download remote changes **without merging** | Safe way to see what's new |
| `git pull` | Fetch **and** merge remote changes | For staying updated (use `--rebase` for cleaner history) |
| `git pull --rebase origin main` | Pull with rebase instead of merge | **Recommended** - avoids merge commits |
| `git push origin <branch>` | Send your commits to remote | To share your work |
| `git push -u origin <branch>` | Push and **set upstream** (track remote branch) | **First push** of a new branch |

---

## 4️⃣ Viewing Changes (Diff) - Your Specific Requests

### 🔍 **How to view what are changes** (General)
| Command | Shows | Example Output |
|---------|-------|----------------|
| `git diff` | **Unstaged changes** only (what you haven't `add`ed) | Lines you modified but didn't stage |
| `git diff --staged` or `--cached` | **Staged changes** only (what you `add`ed) | Changes ready to be committed |
| `git diff HEAD` | **All changes** (staged + unstaged) vs last commit | Complete picture of your work |

### 📄 **How to view new files changes only**
```bash
# Shows only files that are staged (including new files)
git diff --staged --name-only

# Shows status to identify new files
git status
# Then diff specific new file
git diff -- /dev/null path/to/newfile.txt
```

### 📝 **How to view existing file changes only**
```bash
# Show changes to a specific existing file
git diff path/to/existing/file.js

# Show only modified files (not new/untracked)
git diff --name-only
```

### 🎯 **Advanced Diff Use Cases**
| Command | Description | Pro Use Case |
|---------|-------------|--------------|
| `git diff --stat` | Summary view (files changed, insertions/deletions) | Quick overview before committing |
| `git diff <branch1> <branch2>` | Compare two branches | Before merging to see what will change |
| `git diff <commit1> <commit2>` | Compare two commits | Debugging when something broke |
| `git diff --color-words` | Word-level diff (more readable) | For documentation or small changes |
| `git show <commit>` | Show diff of a specific commit | Review a single change in detail |

---

## 5️⃣ Branching & Merging - The Complete Guide

### Branch Operations
| Command | Description | Mindmap Concept |
|---------|-------------|-----------------|
| `git branch` | List **local branches** | See your available workspaces |
| `git branch -a` | List **all** branches (local + remote) | See everything including remote branches |
| `git branch <name>` | Create a new branch (but don't switch) | Prepare a new workspace |
| `git checkout -b <name>` or `git switch -c <name>` | **Create AND switch** to new branch | **Most common** - start work immediately |
| `git checkout <branch>` or `git switch <branch>` | Switch to existing branch | Move between workspaces |

### Branch Management
| Command | Description | Safety Level |
|---------|-------------|--------------|
| `git branch -d <branch>` | **Delete branch** (only if merged) | Safe deletion |
| `git branch -D <branch>` | **Force delete** branch (unmerged changes lost) | **Dangerous** - use with caution |
| `git push origin -d <branch>` | **Delete remote branch** | Clean up remote after merge |

### Merging & Integration
| Command | Description | When to Use |
|---------|-------------|-------------|
| `git merge <branch>` | Merge branch into current branch | Standard workflow |
| `git merge --no-ff <branch>` | **Force merge commit** (preserves branch history) | For feature branch tracking |
| `git rebase <branch>` | **Rebuild** your commits on top of another branch | For clean, linear history (use on feature branches) |

---

## 6️⃣ Remote Operations & Concepts

### Understanding `origin`
- **Concept**: `origin` is just a **nickname** for your remote repository URL
- **Why it matters**: You can have multiple remotes (e.g., `origin`, `upstream`)

| Command | Description | Pro Concept |
|---------|-------------|-------------|
| `git remote -v` | **View all remotes** and their URLs | See where you're pushing to |
| `git remote add upstream <url>` | Add a second remote (common for forks) | Sync from original project |
| `git remote set-url origin <new-url>` | Change remote URL | When repo moves or you switch remotes |

### Mirroring Local Branch to Remote
**Concept**: A "tracking branch" connects your local branch to a remote branch.

```bash
# Create branch and set upstream in one command
git checkout -b feature-branch
git push -u origin feature-branch  # Now your branch "tracks" origin/feature-branch

# After setting upstream, just use:
git push  # Pushes to tracked remote branch
git pull  # Pulls from tracked remote branch

# Check tracking relationships
git branch -vv  # Shows which remote branch each local branch tracks
```

---

## 7️⃣ History Inspection & Debugging

| Command | Description | Pro Power Move |
|---------|-------------|----------------|
| `git log` | Show commit history | Basic timeline |
| `git log --oneline --graph --decorate --all` | **Pretty, visual history** | **Essential** - shows branch structure |
| `git log --follow <file>` | Track file history across renames | Find old changes |
| `git blame <file>` | Show who changed each line | Find the author of a bug |
| `git reflog` | **Show all actions** (safety net) | **Recover lost commits** |

---

## 8️⃣ Undoing & Fixing Mistakes

| Problem | Solution | Description |
|---------|----------|-------------|
| Unstage a file | `git reset <file>` | Remove from staging area, keep changes |
| Discard unstaged changes | `git restore <file>` or `git checkout -- <file>` | **Warning**: Changes are lost |
| Discard everything | `git reset --hard HEAD` | **DANGEROUS**: Resets everything to last commit |
| Fix last commit | `git commit --amend` | Modify last commit (message or content) |
| Undo a published commit | `git revert <commit>` | **Safe undo** - creates a new "revert" commit |
| Recover lost commit | `git reflog` → `git reset --hard <commit>` | **Lifesaver** - find commit hash in reflog |

---

## 9️⃣ Advanced Pro Concepts

### Stashing - The Context Switcher
```bash
git stash           # Save changes temporarily
git stash pop       # Restore last stash
git stash list      # View all stashes
git stash apply stash@{2}  # Apply specific stash
```

### Rebasing - History Rewriting
```bash
# Update your feature branch with main's latest changes
git checkout feature-branch
git rebase main

# Interactive rebase - squash/edit/reorder commits
git rebase -i HEAD~3  # Work on last 3 commits
```

### Cherry-Picking - Surgical Commits
```bash
git cherry-pick <commit-hash>  # Apply a specific commit to current branch
```

---

## 🔟 Pro Developer Best Practices

1. **Always `git status` first** - Know your state before any operation
2. **Commit small, commit often** - Each commit should be one logical change
3. **Use `git pull --rebase`** - Keeps history clean and linear
4. **Never force push on shared branches** - `git push --force` rewrites remote history
5. **Write meaningful commit messages**: "fix: resolve login bug on mobile" > "fix bug"
6. **Branch naming**: `feature/login-page`, `bugfix/api-timeout`, `hotfix/crash-on-start`
7. **Before merging**, always do `git fetch` then `git diff main..your-branch` to review

---

## 🧠 Mindmap Summary: The Git Flow

```mermaid
graph TD
    A[Start: git status] --> B{Any changes?}
    B -->|Yes| C[git add .]
    C --> D[git commit -m "message"]
    D --> E[git pull --rebase]
    E --> F[git push origin branch]
    B -->|No| G{Need to switch?}
    G -->|Yes| H[git checkout -b feature]
    H --> I[Work...]
    I --> A
    G -->|No| J[Done]
```

**Source Credits**: 
- DataCamp's git diff guide , 
- Opensource.com cheatsheet , 
- Graphite git diff tutorial , 
- Git Tower FAQ , 
- Last9 cheatsheet , 
- Official git-scm.com , 
- GitHub Education , 
- Medium best practices 

Print this, keep it handy, and you'll master Git from terminal in no time!