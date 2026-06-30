
# Flutter Version Migration Playbook

A repeatable, step-by-step process for migrating a Flutter project to a new Flutter/Dart version.
Designed to be run with an AI agent in the loop for package analysis and breaking change resolution.

---

## Prerequisites

**Ask before starting:**
- Are you using `fvm` for this project? (yes/no)
  - If yes → assume `fvm` is already installed and configured for this project. All `flutter` commands become `fvm flutter`.
  - If no → use plain `flutter`.
- Has the target Flutter version already been installed?
  - fvm: `fvm install <version>` + `fvm use <version>` must be done by the user beforehand.
  - Non-fvm: Flutter SDK must already be updated to the target version.

> **Assumption throughout this doc:**
> `flutter` = either `flutter` or `fvm flutter` depending on your setup.

---

## Step 0 — Update `pubspec.yaml` Environment Constraints

Manually update the `environment` block in `pubspec.yaml` to match the target Flutter/Dart version:

```yaml
environment:
  sdk: ">=X.Y.Z <4.0.0"       # Dart SDK minimum for target Flutter version
  flutter: ">=X.Y.Z"           # Target Flutter version
```

Look up the correct Dart SDK version that ships with the target Flutter version at:
https://docs.flutter.dev/release/archive

---

## Step 1 — Run `pub upgrade`

```bash
flutter pub upgrade
```

This attempts to upgrade all packages within their existing version constraints.
It will not bump packages past their declared constraint (e.g. `^8.x` will not go to `9.x`).

---

## Step 2 — Capture Outdated Packages

```bash
flutter pub outdated > pub_outdated.txt
```

This writes the full outdated package report to a file so the AI agent can analyse it.

---

## Step 3 — AI Agent Analysis

Prompt the AI agent with:

```
I am migrating flutter version to <TARGET_VERSION> for this project.
Here is the outdated packages report: @pub_outdated.txt
Here is the current pubspec: @pubspec.yaml
I already ran `flutter pub upgrade`.

Identify packages with major version bumps, fetch their changelogs, and for each one tell me:
- What breaking changes exist
- Whether they affect this codebase
- Your recommendation: proceed / skip / needs manual migration

Present as a prioritised list. Flag any packages where a git/path dependency
might cause version conflicts before I attempt the bump.
```

The agent will:
- Identify all packages with **major version bumps** (these need attention)
- Check each package's changelog
- Classify each as: needs migration / safe to bump / skip
- Present a prioritised plan

---

## Step 4 — Work Through Packages One by One

For each package identified in Step 3, the agent will:

1. Search the codebase for usages of the affected APIs
2. Check if any breaking changes actually affect your code
3. Present what needs to change (if anything)

**User decisions at each package:**
- ✅ **Proceed** — bump version + apply code changes
- ⏭ **Skip** — keep on current version (note the reason)
- 🔁 **Defer** — add to a follow-up ticket

**Watch for cross-package conflicts** (common pattern):
- A git/path dependency (e.g. `bot_admin_panel`) may pin an older version of a package
- If conflict arises, check if `dependency_overrides` is safe (especially for compile-time-only packages like code generators)
- If it's a runtime package, revert the bump and note the blocker

---

## Step 5 — Apply Dart Fixes

After all package changes and code migrations are done:

```bash
dart fix --apply
```

This auto-applies any Dart language deprecation fixes (e.g. `withOpacity` → `withValues`, deprecated API usages flagged by the SDK upgrade itself).

Run it once and review the diff — it's generally safe but always worth a quick scan.

---

## Step 6 — Analyse (Optional but Recommended)

```bash
flutter analyze
```

Review any new warnings or errors introduced by the upgrade. Common things to fix:
- Deprecated API warnings from the new Flutter version
- Lint rule changes (if `flutter_lints` was also bumped)
- Null safety edge cases surfaced by stricter analysis

---

## Step 7 — Regenerate Code (if applicable)

If your project uses code generation (`build_runner`), regenerate after package upgrades:

```bash
dart run build_runner build --delete-conflicting-outputs
```

**Always run this if any of these packages were upgraded:**
- `json_serializable` / `json_annotation`
- `copy_with_extension` / `copy_with_extension_gen`
- `envied` / `envied_generator`
- `freezed` / `freezed_annotation`
- Any other `*_gen` package

---

## Step 8 — Build and Verify

```bash
flutter build <target>   # e.g. web, apk, ipa
```

Fix any remaining compile errors before handing off to QA.

---

## Step 9 — QA Handoff

Generate two documents for QA:

1. **Migration Impact Guide** — what changed per package, what QA should focus on
2. **Focused Migration Checklist** — tick-box list of scenarios tied directly to upgraded packages

> See `flutter_335_migration_qa_guide.md` and `flutter_335_migration_focused_checklist.md`
> in this repo as examples of both.

---

## Common Pitfalls & Notes

| Situation | What to do |
|---|---|
| `No resolution was found` on `pub get` | A package has conflicting transitive deps — resolve one package at a time |
| Git dependency blocks an upgrade | Check if `dependency_overrides` is safe (runtime vs compile-time package) |
| `pub upgrade` doesn't bump a package | The constraint in `pubspec.yaml` needs manual update (e.g. `^8.x` → `^9.x`) |
| `build_runner` generates different output | Expected — review diff, fix any `copyWith(null)` on non-nullable fields |
| `dart fix --apply` changes too much | Review the diff — revert individual files if a change looks wrong |
| Package has major bump but no code changes needed | Still verify the package works at runtime — changelogs can miss things |

---

## Quick Reference — Command Sequence

```bash
# 0. Update pubspec.yaml environment block manually

# 1. Upgrade within existing constraints
flutter pub upgrade

# 2. Capture outdated report
flutter pub outdated > pub_outdated.txt

# 3. [AI Agent] Analyse pub_outdated.txt and plan migrations

# 4. [Per package] Bump constraints + apply code changes

# 5. Apply Dart auto-fixes
dart fix --apply

# 6. Analyse
flutter analyze

# 7. Regenerate code (if using build_runner)
dart run build_runner build --delete-conflicting-outputs

# 8. Build
flutter build <target>
```
