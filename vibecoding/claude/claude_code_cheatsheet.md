
# ⚡ Claude Code Cheatsheet

> Your AI coding assistant in the terminal. Run `claude` in any project directory to start.

---

## 🚀 Starting Up

```bash
claude                    # Start in current directory
claude --help             # Show all options
claude -p "your prompt"   # One-shot prompt, no interactive session
claude --version          # Check installed version
```

---

## 💬 Chat Shortcuts (Inside Session)

|Shortcut|Action|
|---|---|
|`Enter`|Send message|
|`Shift+Enter`|New line without sending|
|`↑ / ↓`|Navigate message history|
|`Ctrl+C`|Cancel current response|
|`Ctrl+D`|Exit Claude Code|
|`/help`|Show all slash commands|
|`/clear`|Clear conversation context|
|`/exit`|Quit session|

---

## 🛠️ Slash Commands

```
/help           Show available commands
/clear          Clear the conversation history
/exit           Exit the session
/model          Switch model mid-session
/compact        Summarize history to save context
```

---

## 🧠 How to Talk to Claude Code

**Be specific about what you want:**

```
# ❌ Vague
"fix the bug"

# ✅ Clear
"There's a KeyError on line 42 in app.py when user is None. Fix it with a null check."
```

**Reference files directly:**

```
"Refactor the authenticate() function in src/auth.py to use JWT"
"Add docstrings to all functions in utils/helpers.py"
"Review my entire codebase and suggest performance improvements"
```

**Chain tasks:**

```
"Create a REST API endpoint for /users, add input validation, then write tests for it"
```

---

## 📁 Project Context Tips

Claude Code reads your **entire project** when you start it. Help it understand faster:

```bash
# Run from your project root, not a subfolder
cd ~/projects/my-app && claude

# Mention your stack upfront
"This is a FastAPI + PostgreSQL app. Add a /health endpoint."

# Point to specific files
"Look at models/user.py and add an email validation method"
```

---

## 🔁 Powerful One-Liner Patterns

```bash
# Review a specific file
claude -p "review src/main.py for security issues"

# Generate something and pipe it
claude -p "write a .gitignore for a Python Flask app" > .gitignore

# Fix a file in place
claude -p "add type hints to all functions in utils.py and save the file"

# Explain code
claude -p "explain what the decorator in auth.py does, line by line"

# Generate tests
claude -p "write pytest unit tests for the Calculator class in calc.py"
```

---

## 🗂️ What Claude Code Can Do

|Task|Example Prompt|
|---|---|
|Write code|"Build a CLI todo app in Python"|
|Fix bugs|"Debug why login returns 401 randomly"|
|Refactor|"Refactor this to use async/await"|
|Add tests|"Write tests with 90% coverage for auth.py"|
|Review code|"Review PR changes in src/ for issues"|
|Explain code|"Explain how the middleware pipeline works"|
|Write docs|"Add a README for this project"|
|Run commands|"Run the test suite and fix any failures"|

---

## 🧩 Context Window Tips

Claude Code has a large but **finite** context window. For big projects:

```
# If context gets full, use /compact to summarize history
/compact

# Or start fresh focused on one task
/clear
"Now focus only on the payment module. Here's the issue..."

# Break big tasks into steps
"Step 1: Only read and understand the database models"
(then next message)
"Step 2: Now add a migration for the new 'status' column"
```

---

## ✅ Best Practices

- **Start every session** from your **project root**
- **Be explicit** — mention file names, function names, line numbers
- **Confirm before big changes** — ask Claude to explain before it edits multiple files
- **Use version control** — always have a clean `git status` before big refactors
- **Iterate** — start small, build up. Don't ask for everything in one shot
- **Paste errors** — copy the full stack trace directly into the chat

---

## 🔥 Pro Workflow

```bash
# 1. Start your day
cd ~/project && git pull && claude

# 2. Ask for a quick summary
"Summarize the last 5 commits and tell me what areas of code changed"

# 3. Start a task
"I need to add rate limiting to the /api/login endpoint"

# 4. Review what it did
git diff

# 5. Commit if happy
git add . && git commit -m "feat: add rate limiting to login"
```

---

> 💡 **Golden Rule:** Treat Claude Code like a **senior dev pair programmer** — give it context, be specific, and always review its output before committing.