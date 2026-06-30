
# End-to-End Flutter Feature Workflow with Claude Code

> Example: Adding a "User Profile Edit" feature from scratch

---

## Phase 1 — Scaffold & Orient (5 min)

### Session start prompt

```
Project context: Flutter app, Clean Architecture, Riverpod, GoRouter, fpdart.
See CLAUDE.md for full conventions.

Task: Build a "Edit Profile" feature. User can update displayName and avatarUrl.
Backend: Supabase. User table already exists with these columns.

Before touching any file — show me the folder structure you'll create 
and the files you'll generate. Wait for my approval.
```

Claude should output something like:

```
lib/features/profile/
  data/
    datasources/profile_remote_datasource.dart
    repositories/profile_repository_impl.dart
    models/profile_dto.dart
  domain/
    entities/profile.dart
    repositories/profile_repository.dart     ← abstract interface
    usecases/get_profile.dart
    usecases/update_profile.dart
  presentation/
    screens/edit_profile_screen.dart
    controllers/edit_profile_controller.dart
    widgets/avatar_picker.dart
```

**Review it. Correct it. Then say "go".**

---

## Phase 2 — Domain Layer First

```
Generate the domain layer only:
- Profile entity (freezed) with id, displayName, avatarUrl, email
- ProfileRepository abstract interface (getProfile, updateProfile)
- UpdateProfile use case using Either<Failure, Unit>
- GetProfile use case using Either<Failure, Profile>
Run dart analyze after and fix any issues.
```

**Why domain first:** No external dependencies. Easy to verify correctness before touching data or UI.

---

## Phase 3 — Data Layer

```
Now generate the data layer:
- ProfileDto (freezed + json_serializable) that maps to/from Profile entity
- ProfileRemoteDatasource that calls Supabase `profiles` table
- ProfileRepositoryImpl implementing ProfileRepository
- Handle Supabase exceptions and map to Failure types
Run build_runner after generating models.
```

Check: does the repo return `Either`? Are exceptions caught at the datasource level only?

---

## Phase 4 — Write Tests Before UI

```
Write unit tests for:
1. UpdateProfile use case — mock repository, test success + failure paths
2. ProfileRepositoryImpl — mock datasource, verify DTO→entity mapping
Use mocktail. Follow test structure in test/unit/features/profile/.
```

Run tests:

```
Run `flutter test test/unit/features/profile/` and fix any failures.
```

---

## Phase 5 — State & Controller

```
Generate EditProfileController using AsyncNotifier (Riverpod codegen).
- Expose: currentProfile AsyncValue, updateProfile(name, avatarUrl) method
- On update: optimistically update local state, call use case, revert on failure
- Expose a separate profileUpdateStatus notifier for one-off success/error toasts
```

---

## Phase 6 — UI

```
Generate EditProfileScreen:
- Use ConsumerStatefulWidget
- Form with displayName TextField and avatar picker (tap to pick image, show preview)
- Watch editProfileController for loading state — disable button + show spinner on submit
- Listen to profileUpdateStatus — show SnackBar on success/failure
- Follow AppColors, AppTextStyles, 4px spacing grid from CLAUDE.md
- No logic in build() — all in controller
```

Then separately:

```
Generate the AvatarPicker widget:
- Circular image with edit icon overlay
- Tapping opens image_picker (gallery only)
- Show selected image immediately (optimistic)
- Expose onImageSelected callback — don't handle upload internally
```

---

## Phase 7 — Routing & Wiring

```
Add /profile/edit route to the existing GoRouter config in lib/core/router/.
- Accepts userId as path param
- Protected route (redirect to /login if unauthenticated)
- Show as modal sheet on mobile, side panel on tablet (responsive)
```

---

## Phase 8 — Review & Audit Pass

```
Do a full audit of the profile feature:
1. Are there any unhandled Either left cases?
2. Any hardcoded strings (should be l10n keys)?
3. Any direct Supabase calls outside datasource layer?
4. Missing dispose/cancel for any streams or async operations?
5. Widget tests missing for EditProfileScreen?
Report by file and line number. Don't fix yet — list issues first.
```

Fix issues one by one, verify tests pass after each.

---

## Phase 9 — Widget Tests

```
Write widget tests for EditProfileScreen:
- Renders correctly with loaded profile state
- Shows loading indicator during submit
- Shows error SnackBar on failure (pump fake error from mock controller)
- Submit button disabled while loading
Use pumpWidget with ProviderScope overrides to inject mock controller.
```

---

## Daily Micro-Workflow (for ongoing work)

### Morning session start

```
Continuing work on [feature]. 
Current status: [1-2 sentences].
Today's goal: [specific, completable task].
Relevant files: lib/features/profile/ and test/unit/features/profile/
```

### After a failed test

```
Test failing: [test name]
Error: [paste exact error]
Read the test file and the source file it's testing.
Diagnose the root cause, then fix with minimal change.
Don't refactor anything unrelated.
```

### Before committing

```
Pre-commit check for the profile feature:
- Any TODOs left in code?
- print() calls?
- Hardcoded values that should be constants?
- Any file that's clearly unfinished?
```

### When something is weird/broken

```
Something unexpected is happening: [describe behavior]
Expected: [what should happen]
Actual: [what is happening]
Don't guess — read the relevant files first, then reason step by step.
```

---

## What to Never Let the Agent Do Unreviewed

| Task                   | Risk                     | Do this instead                         |
| ---------------------- | ------------------------ | --------------------------------------- |
| Modify router config   | Can break all navigation | Review diff carefully                   |
| Touch auth logic       | Security                 | Read every line                         |
| Mass rename/refactor   | Hard to revert           | Small PRs, run tests after              |
| Modify generated files | Gets overwritten         | Tell Claude to never touch `*.g.dart`   |
| Add new dependencies   | Conflicts, bloat         | Approve `pubspec.yaml` changes manually |