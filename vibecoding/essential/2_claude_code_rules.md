
 For **Claude Code**, the equivalent is the **`CLAUDE.md`** file in your workspace root.

## How Claude Code Rules Work

| File Name | Location | Auto-Applied? |
|-----------|----------|---------------|
| `CLAUDE.md` | Workspace root | ✅ Yes, automatically |
| `claude.md` | Workspace root | ✅ Yes (case-insensitive) |

## What Claude Code Does

1. **Automatic Detection**: When you start Claude Code in a directory, it looks for `CLAUDE.md`
2. **System Context**: The content is injected as **persistent system instructions** for that session
3. **Project-Scoped**: Rules are tied to the specific project/workspace

## Example `CLAUDE.md` Structure

```markdown
# Project Context
You are working on a Python FastAPI microservices architecture with PostgreSQL and Redis.

## Code Standards
- Use Pydantic v2 models for all data validation
- Follow PEP 8 with 88 character line length (Black formatter)
- Write type hints for all function signatures
- Use `async/await` for all I/O operations

## Architecture Patterns
- Repository pattern for database access
- Service layer for business logic
- Dependency injection via FastAPI's `Depends()`
- Circuit breakers for external API calls

## Testing Requirements
- All new code must have pytest unit tests
- Use `pytest-asyncio` for async test cases
- Maintain >80% code coverage
- Run `pytest` before marking any task complete

## Constraints
- Never use `print()` — use `structlog` for logging
- No raw SQL — use SQLAlchemy 2.0 ORM
- Never commit secrets — use `pydantic-settings` with `.env`

## Useful Commands
- `make test` — run all tests
- `make lint` — run ruff and mypy
- `make format` — run black and isort
```

## Key Differences from Cursor

| Feature | Cursor | Claude Code |
|---------|--------|-------------|
| **File name** | `.cursorrules` | `CLAUDE.md` |
| **Multiple files** | ✅ `.cursor/rules/*.md` | ❌ Single file only |
| **Global rules** | ✅ Settings UI | ❌ Per-project only |
| **Hot reload** | ✅ Changes apply immediately | ⚠️ Restart session to reload |
| **Visibility** | Listed in settings | Ask "what are your instructions?" |

## Verification

To confirm your `CLAUDE.md` is active, ask Claude:
```
What instructions are you following for this project?
```

It should summarize the rules from your `CLAUDE.md` file.

## Pro Tip: Version Control

Add this to your `.gitignore` if you want personal rules that don't affect teammates:
```
CLAUDE.md
```

Or commit a `CLAUDE.md.example` as a template for your team.

---

## Quick Comparison: All Major Tools

| Tool | Config File | Location |
|------|-------------|----------|
| **Cursor** | `.cursorrules` | Workspace root or `.cursor/rules/` |
| **Claude Code** | `CLAUDE.md` | Workspace root |
| **JetBrains Junie** | `.junie/guidelines.md` | Workspace root |
| **GitHub Copilot** | `.github/copilot-instructions.md` | `.github/` folder |
| **Windsurf** | `.windsurfrules` | Workspace root |
| **Aider** | `.aider.conf.yml` or `CONVENTIONS.md` | Workspace root |

The pattern is consistent: **root-level markdown file that the AI agent automatically ingests as system context.**