# Cursor — Equivalent Setup to Claude Code

## File Equivalents

|Claude Code|Cursor|Purpose|
|---|---|---|
|`CLAUDE.md`|`.cursor/rules` (or `cursorrules` file)|Project-level agent instructions|
|`/init`|No equivalent — write manually|Initial setup|
|`/memory`|Persisted via `.cursor/rules`|Long-term context|
|`/compact`|No equivalent — start new chat|Context management|
|`/clear`|New chat (`Ctrl+L`)|Fresh session|

---

## Cursor Rules — File Options

Cursor has **two places** for rules:

### 1. Project Rules — `.cursor/rules/` (preferred, modern)

Directory of `.mdc` files (Markdown with metadata frontmatter).  
Each file can scope to specific file types or paths.

```
.cursor/
  rules/
    main.mdc              ← Global rules, always active
    flutter.mdc           ← Applied when editing .dart files
    testing.mdc           ← Applied when editing test files
    architecture.mdc      ← Applied for feature work
```

### 2. Legacy — `.cursorrules` (root, still works)

Single flat file at project root. Simpler but no scoping.  
**Use `.cursor/rules/` for new projects.**

---

## `.cursor/rules/main.mdc` — Template

```markdown
---
description: Global project rules
alwaysApply: true
---

# Project: MyApp

## Stack
Flutter 3.x, Dart, Riverpod 2.x, GoRouter, Supabase, fpdart

## Architecture
Clean Architecture. Strict layer separation:
- presentation → domain only (never data)
- domain has zero external dependencies
- data implements domain interfaces

## Conventions
- Files: snake_case. Classes: PascalCase. Constants: kCamelCase
- Error handling: Either<Failure, T> — no throwing from repositories
- State: AsyncNotifier / Notifier with @riverpod codegen only
- No setState in features
- No logic in build() methods
- No hardcoded colors/strings — use AppColors, l10n keys

## DO NOT
- Edit *.g.dart or *.freezed.dart files
- Use dynamic types
- Add print() to production code
- Skip Either — always handle Left case in presentation
```

---

## `.cursor/rules/flutter.mdc` — Dart-scoped Rules

```markdown
---
description: Flutter/Dart specific rules
globs: ["**/*.dart"]
alwaysApply: false
---

Always run `dart analyze` mentally before suggesting code.
Prefer const constructors wherever possible.
Widget tests use pumpWidget + ProviderScope overrides.
Use mocktail, not mockito.
Code gen files: run `dart run build_runner build --delete-conflicting-outputs`
```

---

## `.cursor/rules/testing.mdc`

```markdown
---
description: Test file conventions
globs: ["test/**/*.dart"]
alwaysApply: false
---

- Test structure mirrors lib/ structure
- Use mocktail for mocking
- Arrange / Act / Assert pattern with blank lines between
- Test names: "should [expected behavior] when [condition]"
- Mock all external dependencies — no real network calls in unit tests
- Widget tests: always pump frame after interactions
```

---

## Cursor-Specific Features (Claude Code has no equivalent)

### `@codebase` — semantic search your entire repo

```
@codebase How is error handling done in the repository layer?
```

### `@file` — pin specific file in context

```
@file lib/core/router/app_router.dart
Add the /profile/edit route following the existing pattern.
```

### `@docs` — pull in external documentation

```
@docs https://riverpod.dev
Refactor this provider to use the new AsyncNotifier API
```

### `@web` — live web search in prompt

```
@web latest GoRouter nested navigation pattern 2024
Update our router to use this pattern.
```

### Composer vs Chat

- **Chat** (`Ctrl+L`): questions, explanations, review — doesn't edit files directly
- **Composer** (`Ctrl+I`): multi-file edits, feature implementation — use this for actual work
- **Inline** (`Ctrl+K`): quick single-block edits without leaving your file

---

## Prompting Differences: Cursor vs Claude Code

|Situation|Claude Code|Cursor|
|---|---|---|
|Multi-file feature|Natural language task, Claude navigates|Use Composer + `@file` to pin relevant files|
|Run tests|"Run flutter test and fix failures"|Manually run, paste output back|
|Context of whole repo|Auto via file system access|Use `@codebase` for semantic search|
|External docs|Not built-in|`@docs <url>`|
|Inline quick fix|N/A|`Ctrl+K` in editor|

---

## Side-by-Side Summary

```
Claude Code                      Cursor
─────────────────────────────────────────────────────
CLAUDE.md (auto-loaded)    →    .cursor/rules/main.mdc
Subdirectory CLAUDE.md     →    .mdc files with globs
/clear                     →    Ctrl+L (new chat)
/compact                   →    no equivalent
/model                     →    model picker in UI
runs terminal commands     →    you run them, paste output
file system native         →    @codebase, @file for context
```