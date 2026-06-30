# Ruff — Setup & Usage Guide for VSCode

---

## What is Ruff?

Ruff is an extremely fast Python linter and formatter written in Rust.
It replaces all of these tools in one:

| Old tool | What it did | Ruff replaces it |
|---|---|---|
| Flake8 | linting | ✓ |
| isort | import sorting | ✓ |
| pyupgrade | modernise syntax | ✓ |
| pydocstyle | docstring style | ✓ |
| Black | formatting | ✓ |
| pylint | code quality | partial |

**Speed**: 10–100x faster than any individual tool above.

---

## Step 1 — Install Ruff (CLI)

```bash
# Recommended — isolated, always available globally
uv tool install ruff

# or
pip install ruff
pipx install ruff
```

Verify:

```bash
ruff --version
```

---

## Step 2 — Install VSCode Extension

Install from VSCode Marketplace:

```
ext install charliermarsh.ruff
```

Or search **"Ruff"** in VSCode Extensions panel (`Cmd+Shift+X`).

> The extension ships with its own bundled ruff binary — you don't strictly need the CLI install for VSCode to work. But install CLI anyway for terminal usage.

---

## Step 3 — Configure VSCode settings.json

Open your VSCode `settings.json` (`Cmd+Shift+P` → "Open User Settings JSON") and add:

```json
{
  "[python]": {
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
      "source.fixAll.ruff": "always",
      "source.organizeImports.ruff": "always"
    }
  }
}
```

**What each line does:**
- `defaultFormatter` → ruff handles all formatting (replaces Black)
- `formatOnSave` → auto-format every time you hit save
- `source.fixAll.ruff` → auto-apply all safe fixes on save
- `source.organizeImports.ruff` → auto-sort imports on save

---

## Step 4 — Per-Project Config (ruff.toml)

Create a `ruff.toml` in your project root:

```toml
# ruff.toml

line-length = 88          # match Black's default
indent-width = 4

[lint]
select = [
  "E",    # pycodestyle errors
  "F",    # pyflakes
  "W",    # pycodestyle warnings
  "I",    # isort
  "UP",   # pyupgrade
  "B",    # flake8-bugbear
]
ignore = [
  "E501", # line too long (handled by formatter)
]

[format]
quote-style = "double"
indent-style = "space"
```

Or inside `pyproject.toml`:

```toml
[tool.ruff]
line-length = 88

[tool.ruff.lint]
select = ["E", "F", "W", "I", "UP", "B"]
ignore = ["E501"]

[tool.ruff.format]
quote-style = "double"
```

> `ruff.toml` takes priority over `pyproject.toml` if both exist.

---

## Day-to-Day CLI Usage

```bash
# Lint your project
ruff check .                    # check all files
ruff check src/                 # check specific folder
ruff check main.py              # check single file

# Fix automatically
ruff check . --fix              # apply all safe fixes
ruff check . --fix --unsafe-fixes  # also apply unsafe fixes

# Format
ruff format .                   # format all files
ruff format src/                # format folder
ruff format --check .           # dry run — show what would change

# Combined (lint + format in one go)
ruff check . --fix && ruff format .

# Check specific rule
ruff check . --select E501      # only line-length rule
ruff check . --ignore E501      # ignore one rule

# Show rule explanation
ruff rule E501                  # explains what E501 is
```

---

## VSCode Commands (Command Palette)

| Command | What it does |
|---|---|
| `Ruff: Fix all` | applies all safe fixes in current file |
| `Ruff: Format document` | formats current file |
| `Ruff: Show client logs` | debug extension issues |
| `Ruff: Show server logs` | debug language server |

Access via `Cmd+Shift+P` → type "Ruff".

---

## Fix Safety — Safe vs Unsafe

Ruff labels fixes as safe or unsafe:

- **Safe fixes** — applied automatically on save (`source.fixAll.ruff`)
- **Unsafe fixes** — may change behaviour, not applied automatically

To also apply unsafe fixes on save:

```json
{
  "[python]": {
    "editor.codeActionsOnSave": {
      "source.fixAll.ruff": "always"
    }
  }
}
```

And in `ruff.toml`:

```toml
[lint]
unsafe-fixes = true
```

---

## Suppress a Rule (noqa)

Inline suppress for one line:

```python
import os  # noqa: F401        ← suppress unused import warning
x = 1+1    # noqa               ← suppress all rules on this line
```

Hover over a `noqa` comment in VSCode — ruff shows the rule documentation inline.

---

## Disable Rules via Quick Fix

In VSCode, when ruff flags an issue click the lightbulb → "Disable rule via noqa". If you find this adds clutter, disable it in settings:

```json
{
  "ruff.codeAction.disableRuleComment": {
    "enable": false
  }
}
```

---

## Jupyter Notebook Support

Ruff works on `.ipynb` files automatically from version 0.6.0+. No extra config needed — linting and formatting work the same as `.py` files.

---

## Common Rule Codes Reference

| Code | Category | What it catches |
|---|---|---|
| `E` | pycodestyle | spacing, indentation, syntax style |
| `F` | pyflakes | unused imports, undefined names |
| `W` | warnings | whitespace, deprecated features |
| `I` | isort | import order |
| `UP` | pyupgrade | old Python syntax (use f-strings etc.) |
| `B` | bugbear | likely bugs and design issues |
| `C` | complexity | McCabe complexity |
| `N` | pep8-naming | naming conventions |
| `D` | pydocstyle | docstring style |
| `S` | bandit | security issues |

Enable all at once (aggressive):

```toml
[lint]
select = ["ALL"]
ignore = ["D", "ANN"]   # ignore docstrings + annotations if too noisy
```

---

## .ruffignore — Exclude Files

Create `.ruffignore` in project root (same syntax as `.gitignore`):

```
build/
dist/
*.generated.py
migrations/
node_modules/
.dart_tool/
```

Or in `ruff.toml`:

```toml
exclude = [
  "build",
  "dist",
  "migrations",
  "*.generated.py",
]
```

---

## Upgrade Ruff

```bash
uv tool upgrade ruff
# or
pip install --upgrade ruff
```

---

## Quick Summary

| Task | Command |
|---|---|
| Lint all files | `ruff check .` |
| Fix all safe issues | `ruff check . --fix` |
| Format all files | `ruff format .` |
| Lint + fix + format | `ruff check . --fix && ruff format .` |
| Explain a rule | `ruff rule F401` |
| Format on save (VSCode) | add settings.json config above |
| Suppress one line | `# noqa: E501` |

---

*Reference: [docs.astral.sh/ruff](https://docs.astral.sh/ruff)*