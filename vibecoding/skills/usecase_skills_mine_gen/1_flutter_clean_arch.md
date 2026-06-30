---

## name: flutter-clean-arch version: 1.0.0 description: | Scaffolds and implements Flutter features using Clean Architecture. Use when user asks to add a feature, screen, module, or repository. Also applies when debugging, refactoring, or reviewing Flutter code. tags: [flutter, dart, clean-architecture, riverpod] compatibility: claude-code, cursor

# Flutter Clean Architecture Skill

## Stack Assumptions

- Flutter 3.x, Dart 3.x
- State: Riverpod 2.x with code generation (`@riverpod`)
- Error handling: `fpdart` — `Either<Failure, T>` everywhere in domain/data
- Routing: GoRouter
- Models: `freezed` + `json_serializable`
- Testing: `flutter_test` + `mocktail`
- Network: `dio`
- No `setState` in features. No `StatefulWidget` unless absolutely necessary for animation.

---

## Layer Rules (Non-Negotiable)

### Domain Layer

- Zero external dependencies (no Flutter imports, no packages except `fpdart`)
- Contains: entities (freezed), abstract repository interfaces, use cases
- Use cases are single-method classes with `call()`:
    
    ```dart
    class GetUser {  final UserRepository _repo;  const GetUser(this._repo);  Future<Either<Failure, User>> call(String id) => _repo.getUser(id);}
    ```
    
- Entities use `freezed`, immutable, no JSON logic

### Data Layer

- Implements domain repository interfaces
- Contains: DTOs (with `fromJson`/`toJson`), datasources, repository implementations
- All exceptions caught at datasource level — never bubble up
- Repository maps datasource exceptions to `Failure` types and returns `Left(Failure(...))`
- DTOs have `.toDomain()` method to convert to entity

### Presentation Layer

- Controllers: `AsyncNotifier` or `Notifier` with `@riverpod` codegen
- Screens: `ConsumerWidget` or `ConsumerStatefulWidget`
- No business logic in `build()` — ever
- All colors from `AppColors`, text from `AppTextStyles`, spacing multiples of 4px
- Hardcoded user-visible strings → l10n keys only

---

## Folder Structure (per feature)

```
lib/features/<feature_name>/
  data/
    datasources/
      <feature>_remote_datasource.dart
      <feature>_local_datasource.dart   ← only if caching needed
    models/
      <feature>_dto.dart                ← freezed + json_serializable
    repositories/
      <feature>_repository_impl.dart
  domain/
    entities/
      <feature>.dart                    ← freezed entity
    repositories/
      <feature>_repository.dart         ← abstract interface
    usecases/
      get_<feature>.dart
      create_<feature>.dart
      update_<feature>.dart
      delete_<feature>.dart             ← only what's needed
  presentation/
    screens/
      <feature>_screen.dart
    controllers/
      <feature>_controller.dart         ← @riverpod AsyncNotifier
    widgets/
      <feature specific widgets>.dart
test/
  unit/features/<feature_name>/
    data/
    domain/
    presentation/
  widget/features/<feature_name>/
```

---

## Execution Order

When asked to build a feature, ALWAYS follow this order:

1. **Confirm plan** — list files to be created, wait for approval
2. **Domain layer** — entities → repository interface → use cases
3. **Data layer** — DTO → datasource → repository impl
4. **Run codegen** — `dart run build_runner build --delete-conflicting-outputs`
5. **Unit tests** — use cases + repository impl (mock datasource with mocktail)
6. **Controller** — AsyncNotifier with @riverpod
7. **UI** — screen + widgets
8. **Widget tests** — pump screen with ProviderScope overrides
9. **Route** — add to GoRouter
10. **Audit pass** — check for unhandled Lefts, hardcoded values, print statements

Never skip steps or reorder. Never write UI before domain is solid.

---

## Code Patterns

### Failure type

```dart
@freezed
class Failure with _$Failure {
  const factory Failure.server(String message) = ServerFailure;
  const factory Failure.network() = NetworkFailure;
  const factory Failure.notFound() = NotFoundFailure;
  const factory Failure.unknown() = UnknownFailure;
}
```

### Repository impl pattern

```dart
class UserRepositoryImpl implements UserRepository {
  final UserRemoteDatasource _remote;
  const UserRepositoryImpl(this._remote);

  @override
  Future<Either<Failure, User>> getUser(String id) async {
    try {
      final dto = await _remote.getUser(id);
      return Right(dto.toDomain());
    } on NetworkException {
      return Left(Failure.network());
    } on NotFoundException {
      return Left(Failure.notFound());
    } catch (e) {
      return Left(Failure.unknown());
    }
  }
}
```

### Controller pattern

```dart
@riverpod
class UserController extends _$UserController {
  @override
  FutureOr<User?> build() => null;

  Future<void> loadUser(String id) async {
    state = const AsyncLoading();
    final result = await ref.read(getUserProvider)(id);
    state = result.fold(
      (failure) => AsyncError(failure, StackTrace.current),
      (user) => AsyncData(user),
    );
  }
}
```

### Either handling in UI (never ignore Left)

```dart
final result = await ref.read(updateUserProvider(id));
result.fold(
  (failure) => _showError(context, failure),
  (user) => _showSuccess(context),
);
```

---

## Testing Patterns

### Use case test

```dart
void main() {
  late GetUser usecase;
  late MockUserRepository mockRepo;

  setUp(() {
    mockRepo = MockUserRepository();
    usecase = GetUser(mockRepo);
  });

  test('should return User when repository succeeds', () async {
    // Arrange
    when(() => mockRepo.getUser(any()))
        .thenAnswer((_) async => Right(tUser));

    // Act
    final result = await usecase('user-123');

    // Assert
    expect(result, Right(tUser));
    verify(() => mockRepo.getUser('user-123')).called(1);
  });

  test('should return Failure when repository fails', () async {
    when(() => mockRepo.getUser(any()))
        .thenAnswer((_) async => Left(Failure.network()));

    final result = await usecase('user-123');

    expect(result, Left(Failure.network()));
  });
}
```

### Widget test

```dart
void main() {
  testWidgets('shows loading indicator while fetching', (tester) async {
    await tester.pumpWidget(
      ProviderScope(
        overrides: [
          userControllerProvider.overrideWith(() => FakeLoadingController()),
        ],
        child: MaterialApp(home: UserScreen()),
      ),
    );
    expect(find.byType(CircularProgressIndicator), findsOneWidget);
  });
}
```

---

## DO NOT (Hard Rules)

- ❌ No `dynamic` or untyped `Map<String, dynamic>` leaking into domain
- ❌ No `throw` from repository — always `Left(Failure(...))`
- ❌ No direct datasource calls from presentation
- ❌ No `print()` — use logger
- ❌ No hardcoded colors, strings, or spacing magic numbers
- ❌ Never edit `*.g.dart` or `*.freezed.dart`
- ❌ No `StateProvider` for complex state — use `Notifier`/`AsyncNotifier`
- ❌ Don't skip the Either Left case — always handle failure in UI

---

## Useful Commands to Run After Generation

```bash
# Code generation (always after adding freezed/json models)
dart run build_runner build --delete-conflicting-outputs

# Verify no analysis errors
dart analyze

# Run feature tests
flutter test test/unit/features/<feature_name>/
flutter test test/widget/features/<feature_name>/

# Auto-fix lints
dart fix --apply
```