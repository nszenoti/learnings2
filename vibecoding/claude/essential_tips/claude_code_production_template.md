
# CLAUDE.md

> AI agent memory file. Read at every session start. Keep this updated as the project evolves.

---

## Project Overview

- **Name**: MyApp
- **Type**: [e.g. Flutter mobile app / Next.js SaaS / REST API]
- **Purpose**: [1-2 sentences — what does this app do and for whom]
- **Stage**: [MVP / Production / Maintenance]

---

## Tech Stack

```
Frontend:   Flutter 3.x (Dart)
Backend:    Node.js + Fastify / Firebase / Supabase
DB:         PostgreSQL via Prisma / Firestore
State:      Riverpod 2.x
Auth:       Firebase Auth
CI/CD:      GitHub Actions → Firebase App Distribution
```

---

## Repo Structure

```
lib/
  features/          # Feature-first structure
    auth/
      data/          # Repositories, datasources, DTOs
      domain/        # Entities, use cases, interfaces
      presentation/  # Screens, widgets, controllers
  core/
    router/          # GoRouter config
    theme/           # AppTheme, colors, typography
    utils/           # Extensions, helpers
    widgets/         # Shared UI components
test/
  unit/
  widget/
  integration/
```

---

## Conventions

### Naming

- Files: `snake_case.dart`
- Classes: `PascalCase`
- Variables/methods: `camelCase`
- Constants: `kCamelCase` (with `k` prefix)
- Private members: `_leadingUnderscore`
- Feature folders mirror `features/<name>/data|domain|presentation`

### Architecture

- **Clean Architecture** — strict layer separation. Presentation never touches data directly.
- Use cases are single-method classes (`call()`)
- Repositories defined as abstract interfaces in domain, implemented in data
- No business logic in widgets or controllers — only in use cases

### State Management

- Riverpod 2.x with code generation (`@riverpod`)
- `AsyncNotifier` for async state, `Notifier` for sync
- Never use `StateProvider` for complex state

### Error Handling

- Use `Either<Failure, T>` (fpdart) for domain layer returns
- Map failures to user-facing messages in presentation layer only
- Never `throw` from repository — return `Left(Failure(...))`

### Styling

- All colors from `AppColors` — no hardcoded hex values
- All text styles from `AppTextStyles`
- Spacing: multiples of 4px only (`4, 8, 12, 16, 24, 32`)
- No magic numbers in UI code

---

## Commands

```bash
# Dev
flutter run                        # Run app
flutter run --flavor dev -t lib/main_dev.dart  # Dev flavor

# Test
flutter test                       # All tests
flutter test test/unit/            # Unit only
flutter test --coverage            # With coverage

# Code gen
dart run build_runner build --delete-conflicting-outputs
dart run build_runner watch        # Watch mode

# Lint
dart analyze
dart fix --apply

# Build
flutter build apk --flavor prod -t lib/main_prod.dart
flutter build ios --flavor prod -t lib/main_prod.dart
```

---

## Environment & Config

- Env vars via `--dart-define` (never hardcode)
- Flavor configs in `lib/core/config/app_config.dart`
- Secrets never committed — stored in GitHub Actions secrets / `.env` (gitignored)

---

## Testing Standards

- Unit tests for all use cases and repositories
- Widget tests for all non-trivial screens
- Mock with `mocktail` (not mockito)
- Test files mirror `lib/` structure under `test/`
- Min coverage target: 70%

---

## DO NOT

- ❌ No `print()` in production code — use logger
- ❌ No `dynamic` or untyped `Map` — always type explicitly
- ❌ No logic in `build()` methods
- ❌ No direct `http` package usage — go through repository layer
- ❌ Never edit generated files (`*.g.dart`, `*.freezed.dart`)
- ❌ No `setState` in features — Riverpod only
- ❌ No hardcoded strings visible to users — use l10n

---

## Key Dependencies

```yaml
# State
riverpod: ^2.x
flutter_riverpod: ^2.x
riverpod_annotation: ^2.x

# Functional
fpdart: ^1.x

# Routing
go_router: ^13.x

# Network
dio: ^5.x

# Models
freezed: ^2.x
json_serializable: ^6.x

# Testing
mocktail: ^1.x
```

---

## Current Focus / Active Work

<!-- Update this section regularly — helps Claude orient quickly -->

- [ ] Feature in progress: [name]
- [ ] Known broken: [describe]
- [ ] Do not touch: [files or modules currently unstable]
- [ ] Blocked on: [dependency / decision]

---

## Decisions Log

<!-- Record key architectural decisions so Claude doesn't re-question them -->

| Decision           | Rationale                                   | Date    |
| ------------------ | ------------------------------------------- | ------- |
| Riverpod over Bloc | Less boilerplate, code gen, team preference | 2024-01 |
| fpdart for Either  | Explicit error handling without exceptions  | 2024-01 |
| GoRouter           | Nested nav, deep linking, type-safe routes  | 2024-02 |