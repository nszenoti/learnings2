
   You've got the concept almost right, but let me clarify the distinction more precisely:

---

## The Correct Mental Model

| | **System Prompt / Project Rules** | **Skills** |
|---|---|---|
| **Purpose** | **Global behavior & constraints** | **Specific workflow execution** |
| **When Active** | Always | On demand (triggered) |
| **Scope** | Entire project | Single task or pattern |
| **Analogy** | **Company culture & standards** | **Playbooks for specific procedures** |

---

## Your Flutter Example — Corrected

### ❌ Incorrect Understanding
> "Skills define how BLoC should look (state/event structure)"

### ✅ Correct Understanding

| | **What It Contains** | **Example** |
|---|---|---|
| **System Rules** (`.cursorrules` / `CLAUDE.md`) | "We use BLoC pattern. Always use sealed classes for states. Events are immutable. Repository pattern for data layer." | Global constraints that apply to every interaction |
| **Skills** | Step-by-step workflow: "1. Create feature folder 2. Generate bloc files (bloc, event, state) 3. Add dependency injection 4. Connect to UI 5. Write widget tests" | Reusable procedure for scaffolding a feature |

---

## Concrete Flutter Example

### System Rules (`.cursorrules`)
```markdown
# Flutter Project Standards

## Architecture
- Use BLoC pattern for state management
- States: sealed classes with freezed (not enums)
- Events: immutable, @immutable annotation
- Repository pattern for all data access

## Code Style
- Always use `const` constructors when possible
- Prefer `flutter_bloc` over `provider` or ` Riverpod`
- File naming: `feature_name_bloc.dart`, `feature_name_event.dart`, `feature_name_state.dart`

## Constraints
- Never put business logic in widgets
- Never use `setState` for complex state
- Always write widget tests for BLoC integration
```

### Skill (`.claude/commands/create-bloc-feature.md`)
```markdown
---
name: create-bloc-feature
description: Scaffold a complete BLoC feature with all boilerplate
---

## Trigger
When user says: "create BLoC feature [name]" or "scaffold feature [name]"

## Steps

1. **Create folder structure**
   - `lib/features/{name}/`
   - `lib/features/{name}/bloc/`
   - `lib/features/{name}/view/`
   - `test/features/{name}/`

2. **Generate BLoC files**
   - `{name}_bloc.dart` — extends Bloc<Event, State>
   - `{name}_event.dart` — sealed class with Freezed
   - `{name}_state.dart` — sealed class with Freezed states: initial, loading, loaded, error

3. **Add dependency injection**
   - Update `lib/injection.dart` with `getIt.registerFactory(() => {Name}Bloc(...))`

4. **Create view**
   - `{name}_page.dart` — BlocProvider wrapper
   - `{name}_view.dart` — BlocBuilder implementation

5. **Generate tests**
   - `bloc/{name}_bloc_test.dart` — bloc_test package
   - `view/{name}_view_test.dart` — widget tests

6. **Run validation**
   - `flutter analyze`
   - `flutter test` (new tests only)

7. **Show summary**
   - List created files
   - Show git diff stats
```

---

## Key Difference

| Aspect | Rules | Skills |
|--------|-------|--------|
| **BLoC state structure** | "Use sealed classes, not enums" | "Generate the 4 standard states: initial, loading, loaded, error" |
| **Where defined** | `.cursorrules` / `CLAUDE.md` | `.claude/commands/*.md` |
| **When applied** | Every AI response | Only when `/create-bloc-feature` is invoked |
| **Flexibility** | Constraints you must follow | Procedure you can execute |

---

## Simple Analogy

| | **Kitchen Analogy** |
|---|---|
| **System Rules** | "We are a French restaurant. Use butter, not oil. Always plate elegantly. Taste before serving." |
| **Skills** | "Recipe for Beef Bourguignon: Step 1 — sear meat, Step 2 — sauté vegetables, Step 3 — add wine..." |

You **always** follow the restaurant standards (rules), but you **only** execute the recipe (skill) when someone orders that dish.

---

## Summary

| Your Need | Use |
|-----------|-----|
| "How should BLoC states be structured?" | **System Rules** — define once, applies everywhere |
| "Create a new BLoC feature with all boilerplate" | **Skills** — execute on demand, follows the rules |

Does this distinction make sense now?