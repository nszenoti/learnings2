
# Flutter Prompt Templates for Cursor/Copilot: Stop Being a Naive Explainer

Here are battle-tested prompt templates for Flutter development. **Copy-paste these directly** and fill in the blanks.

---

## **Step 0: Set Up Your Universal Context File**

Create `.cursor/skills.md` or `.github/copilot-instructions.md`:

```markdown
# Flutter Project AI Rules

## Architecture
- Clean Architecture: Presentation → Domain → Data layers
- Feature-based organization: `lib/features/[feature_name]/`
- Single-file pattern: provider → interface → implementation
- State management: Riverpod + BLoC pattern

## Code Standards
- Always use widget classes (StatelessWidget/ConsumerWidget), NEVER helper methods that return widgets
- Use `const` constructors everywhere possible
- Platform-adaptive widgets: Use `.adaptive` constructors
- Immutability: All model classes use `@freezed` + `@immutable`

## Dependencies
- Riverpod for DI/state
- go_router for navigation  
- Either<Failure, T> for error handling
- build_runner for code generation

## Testing
- Unit tests: `test/`
- Widget tests: `test/widget/`
- Integration tests: `integration_test/`
- Use `package:checks` for assertions

## Code Generation Commands
```bash
# Always run after model changes
dart run build_runner watch --delete-conflicting-outputs
```

## Never Do
- No side effects in provider initialization
- No ephemeral state in providers (use hooks instead)
- No expensive operations in build() methods
```

**This single file eliminates 80% of your context problems.**

---

## **Essential Flutter Prompt Templates**

### **Template Structure Legend:**
- `{{placeholders}}` = Your dynamic content
- `@file.dart` = Cursor's file reference
- `#file:path` = Copilot's file reference

---

## **1. Adding Routing (go_router)**

### ❌ Poor Prompt:
```
"add routing to my app"
```

### ✅ Effective Prompt:
```
Context: Need to setup go_router with auth guards for {{app_name}}

Task: Generate router configuration in @lib/core/ravigation/app_router.dart:

1. Routes:
   - / (HomePage)
   - /login (LoginPage) - public
   - /dashboard (DashboardPage) - requires auth
   - /profile/:id (ProfilePage) - requires auth

2. Authentication guard using @lib/features/auth/providers/auth_provider.dart

3. Deep link support for /profile/{id}

4. Shell route with bottom navigation (Home, Dashboard, Settings)

5. Error page for unknown routes

6. Smooth Material page transitions

Run `flutter analyze` after generation to verify.

Reference existing pattern from @lib/main.dart current MaterialApp setup.
```

**Key Patterns Used:**
- Specified exact file location
- Referenced existing auth provider
- Listed all routes with parameters
- Included verification step
- Referenced existing code pattern

**Expected:** Complete router.dart file with guarded routes in one shot.

---

## **2. Adding Platform-Specific Code (Stubs)**

### ❌ Poor Prompt:
```
"add platform specific code for ios and android"
```

### ✅ Effective Prompt:
```
Context: Need platform-specific implementation for {{feature_name}}

Task: Create platform channel stubs following existing pattern @lib/features/notifications/services/notification_service.dart:

1. Generate:
   - @lib/features/{{feature}}/services/{{feature}}_platform_interface.dart (abstract class)
   - @lib/features/{{feature}}/services/{{feature}}_android.dart (Android implementation)
   - @lib/features/{{feature}}/services/{{feature}}_ios.dart (iOS implementation)
   - @lib/features/{{feature}}/services/{{feature}}_provider.dart (Riverpod provider)

2. PlatformInterface must define:
   ```dart
   Future<Either<Failure, T>> {{method}}();
   ```

3. Android implementation: Use MethodChannel('com.yourapp.channel')
   iOS implementation: Use MethodChannel('com.yourapp.channel')

4. Handle PlatformException with try/catch, convert to Failure

5. Add to @pubspec.yaml:
   ```yaml
   plugin_platform_interface: ^2.0.0
   ```

Follow the exact error handling pattern from @lib/core/errors/failure.dart
```

**Key Patterns Used:**
- Points to existing implementation as template
- Specifies exact file structure (interface + platform impls)
- Defines MethodChannel naming convention
- Includes dependency management
- References error handling pattern

**Expected:** Complete platform channel setup with proper error handling.

---

## **3. Creating Helpers/Utils**

### ❌ Poor Prompt:
```
"make a validator function"
```

### ✅ Effective Prompt:
```
Context: Need reusable validation utilities for forms

Task: Create @lib/core/utils/validators.dart with:

1. String Validators:
   - `String? validateEmail(String? value)` - RFC 5322 compliant
   - `String? validatePhone(String? value)` - international format
   - `String? validateNotEmpty(String? value)`

2. Rules:
   - Return null for valid input
   - Return user-friendly error string for invalid
   - Trim whitespace before validation

3. Add comprehensive tests in @test/core/utils/validators_test.dart:
   - Test valid/invalid cases
   - Test edge cases (null, empty, whitespace)
   - Use `test` and `expectLater` pattern

4. Export from @lib/core/utils/utils.dart barrel file

Reference existing test pattern from @test/core/utils/string_extensions_test.dart
```

**Key Patterns Used:**
- Lists exact function signatures
- Defines validation rules (null = valid)
- Demands tests in same prompt
- References existing test pattern
- Specifies barrel file export

**Expected:** Validator.dart + comprehensive test file + updated barrel file.

---

## **4. Adding a Complete Feature (BLoC + UI)**

### ❌ Poor Prompt:
```
"add user profile feature"
```

### ✅ Effective Prompt:
```
Context: Scaffold complete {{feature_name}} feature using Clean Architecture

Task: Generate feature structure @lib/features/{{feature_name}}/:

1. **Domain Layer**:
   - Entity: `{{Feature}}Entity` with @freezed (id, name, createdAt)
   - Repository interface: `I{{Feature}}Repository`
   - Failure: `{{Feature}}Failure extends Failure`

2. **Data Layer**:
   - Datasource interface + implementation (API/local)
   - Model: `{{Feature}}Model` extends entity
   - Repository implementation using Either

3. **Presentation Layer**:
   - BLoC: Events (Load{{Feature}}, Create{{Feature}}), States (Loading, Loaded, Error)
   - Page: `{{Feature}}Page` with Scaffold
   - Widgets: `{{Feature}}List`, `{{Feature}}Card`, `{{Feature}}Form`
   - Provider: Riverpod repository provider

4. **Tests**:
   - BLoC test using bloc_test
   - Widget test for page
   - Mock repository with mocktail

5. **Code Generation**:
   - Add to @pubspec.yaml: freezed, json_serializable
   - Place build_runner command at top of generated files

Reference existing feature structure from @lib/features/todos/

Run generation: `dart run build_runner watch --delete-conflicting-outputs`
```

**Key Patterns Used:**
- Specifies Clean Architecture layers explicitly
- Uses @freezed for immutability
- Demands test coverage upfront
- Includes code generation workflow
- References existing feature as template

**Expected:** Complete feature with 8-10 files, all layers, tests, and build_runner ready.

---

## **5. API Integration (Dio + Retrofit)**

### ❌ Poor Prompt:
```
"add api client for user endpoints"
```

### ✅ Effective Prompt:
```
Context: Create type-safe API client for {{api_name}}

Task: Setup in @lib/features/{{feature}}/data/datasources/:

1. Generate Retrofit client `{{api_name}}_api_client.dart`:
   ```dart
   @RestApi(baseUrl: 'https://api.yourapp.com')
   abstract class {{ApiName}}ApiClient {
     factory {{ApiName}}ApiClient(Dio dio) = _{{ApiName}}ApiClient;
     
     @GET('/users')
     Future<List<UserModel>> getUsers();
     
     @POST('/users')
     Future<UserModel> createUser(@Body() CreateUserDto dto);
   }
   ```

2. Create Dio configuration in @lib/core/network/dio_provider.dart:
   - Add interceptor for logging
   - Add auth token from @lib/features/auth/providers/token_provider.dart
   - Timeout: 30s connect, 30s receive

3. Add dependencies to @pubspec.yaml:
   ```yaml
   retrofit: ^4.0.0
   dio: ^5.0.0
   retrofit_generator: ^8.0.0
   ```

4. Generate code: Place command at top of file
   ```bash
   dart run build_runner build --delete-conflicting-outputs
   ```

5. Error handling: Wrap in try/catch, convert DioException to NetworkFailure

Reference existing API pattern from @lib/features/auth/data/datasources/auth_api.dart
```

**Key Patterns Used:**
- Provides exact Retrofit annotations
- Specifies Dio config with timeouts
- Includes dependency management
- Places build command in file
- References auth pattern for token injection

**Expected:** Type-safe API client with proper error handling and Dio config.

---

## **6. State Management Setup (Riverpod)**

### ❌ Poor Prompt:
```
"add riverpod provider for user"
```

### ✅ Effective Prompt:
```
Context: Create Riverpod provider for {{feature}} following our single-file pattern

Task: Generate @lib/features/{{feature}}/providers/{{feature}}_provider.dart:

1. Structure (in this exact order):
   ```dart
   // 1. Riverpod provider
   @riverpod
   {{Feature}}Repository {{feature}}Repository({{Feature}}RepositoryRef ref) {
     return {{Feature}}RepositoryImpl(
       apiClient: ref.watch({{feature}}ApiClientProvider),
       localDataSource: ref.watch({{feature}}LocalDataSourceProvider),
     );
   }
   
   // 2. Repository interface
   abstract class I{{Feature}}Repository { ... }
   
   // 3. Repository implementation
   class {{Feature}}RepositoryImpl implements I{{Feature}}Repository { ... }
   ```

2. Follow Riverpod DO/DON'T from @skills.md
   - NO side effects in provider initialization
   - NO ephemeral state

3. Add provider test in @test/features/{{feature}}/providers/{{feature}}_provider_test.dart
   - Test provider overrides
   - Verify dependency injection

4. Export provider from @lib/features/{{feature}}/{{feature}}.dart barrel file

Reference exact pattern from @lib/features/auth/providers/auth_provider.dart
```

**Key Patterns Used:**
- Enforces single-file pattern (provider → interface → impl)
- References project-specific Riverpod rules
- Requires provider-specific tests
- Uses barrel file exports
- Points to existing pattern

**Expected:** Properly structured provider file with test and export.

---

## **7. Form Validation (Multi-field)**

### ❌ Poor Prompt:
```
"make a login form with validation"
```

### ✅ Effective Prompt:
```
Context: Create login form with validation and Riverpod state

Task: Generate complete login form @lib/features/auth/presentation/widgets/login_form.dart:

1. Widget Structure:
   - ConsumerStatefulWidget: `LoginForm`
   - Fields: email (TextEditingController), password (TextEditingController)
   - Validation: Use @lib/core/utils/validators.dart
   - Obscure text toggle for password

2. Validation Flow:
   - On submit: Validate all fields
   - Show error text below invalid fields
   - Enable button only when all valid

3. State Management:
   - Create form state notifier @lib/features/auth/presentation/notifiers/login_form_notifier.dart
   - States: initial, validating, valid, invalid
   - Use StateNotifierProvider

4. Styling:
   - Match @lib/core/theme/app_theme.dart
   - Use AppColors.primary, AppTextStyles.bodyLarge
   - Add Platform adaptive buttons

5. Keyboard handling:
   - Dismiss on tap outside
   - Next/done actions on text fields

6. Test: Widget test in @test/features/auth/presentation/widgets/login_form_test.dart
   - Test validation messages
   - Test button enable/disable

Run `flutter test` before considering complete.
```

**Key Patterns Used:**
- Specifies widget type (ConsumerStatefulWidget)
- References existing validator utilities
- Demands separate state notifier
- Specifies theme constants
- Includes platform-specific UI
- Requires keyboard UX handling

**Expected:** Production-ready form with validation, state management, theming, and tests.

---

## **8. Theme/Dark Mode Implementation**

### ❌ Poor Prompt:
```
"add dark mode support"
```

### ✅ Effective Prompt:
```
Context: Implement Material 3 dynamic theming with dark mode support

Task: Update @lib/core/theme/app_theme.dart:

1. Use ColorScheme.fromSeed():
   ```dart
   static ColorScheme get lightScheme => ColorScheme.fromSeed(
     seedColor: AppColors.primary,
     brightness: Brightness.light,
   );
   
   static ColorScheme get darkScheme => ColorScheme.fromSeed(
     seedColor: AppColors.primary,
     brightness: Brightness.dark,
   );
   ```

2. Define ThemeData:
   - Light theme with `theme: ThemeData(...)`
   - Dark theme with `darkTheme: ThemeData(...)`
   - Add themeMode: ThemeMode.system to @lib/main.dart MaterialApp

3. Create ThemeExtension for custom tokens:
   - @lib/core/theme/app_theme_extensions.dart
   - Define AppColorExtension, AppTextExtension
   - Implement for both light and dark

4. Widget integration:
   - Update @lib/core/widgets/app_button.dart to use WidgetStateProperty
   - Update @lib/core/widgets/app_card.dart to use surface colors

5. Add theme toggle in @lib/features/settings/presentation/pages/settings_page.dart:
   - Radio buttons: System, Light, Dark
   - Persist selection in SharedPreferences
   - Use Riverpod provider for theme state

Reference Material 3 guidelines and existing widget patterns.
```

**Key Patterns Used:**
- Specifies exact ColorScheme API
- References WidgetStateProperty for states
- Demands ThemeExtension for custom tokens
- Includes persistence logic
- Points to specific widgets to update

**Expected:** Complete Material 3 theming system with toggle and persistence.

---

## **9. Background Task (Isolates)**

### ❌ Poor Prompt:
```
"run this function in background"
```

### ✅ Effective Prompt:
```
Context: Create isolate worker for expensive {{operation_name}} operation

Task: Generate in @lib/core/isolates/{{operation}}_isolate.dart:

1. Isolate entry point:
   ```dart
   Future<void> _{{operation}}IsolateEntry(SendPort sendPort) async {
     // Operation implementation
   }
   ```

2. Isolate manager class:
   ```dart
   class {{Operation}}IsolateManager {
     Future<Result> execute(List<int> data) async {
       return await compute(_{{operation}}Worker, data);
     }
   }
   ```

3. Follow isolate best practices from @skills.md:
   - Use `compute()` sparingly
   - Pass minimal data (use indices, not large objects)
   - Handle isolate errors with catchError

4. Add usage example in @lib/features/{{feature}}/usecases/{{operation}}_usecase.dart
   - Show injection of isolate manager
   - Show error handling

5. Test: @test/core/isolates/{{operation}}_isolate_test.dart
   - Mock compute function
   - Test error propagation

Reference existing isolate pattern from @lib/core/isolates/image_compression_isolate.dart
```

**Key Patterns Used:**
- Specifies compute() usage (Flutter best practice)
- References isolate rules from skills.md
- Demands minimal data passing
- Includes error handling strategy
- Points to existing isolate example

**Expected:** Proper isolate setup with manager class, usage example, and test.

---

## **10. Testing Strategy (Unit + Widget)**

### ❌ Poor Prompt:
```
"write test for user service"
```

### ✅ Effective Prompt:
```
Context: Write comprehensive tests for @lib/features/user/services/user_service.dart

Task: Create @test/features/user/services/user_service_test.dart:

1. Setup:
   - Use `TestWidgetsFlutterBinding.ensureInitialized()`
   - Create mock UserRepository with mocktail
   - Define setUp() and tearDown()

2. Test cases:
   ```dart
   test('getUser returns User when repository succeeds', () async {
     // Arrange
     when(() => mockRepo.getUser('123')).thenAnswer((_) async => Right(testUser));
     
     // Act
     final result = await userService.getUser('123');
     
     // Assert
     expect(result.isRight(), true);
     expect(result.fold((l) => null, (r) => r), equals(testUser));
   });
   
   test('getUser returns Failure when repository fails', () async {
     // Arrange
     when(() => mockRepo.getUser('123')).thenAnswer((_) async => Left(ServerFailure()));
     
     // Act
     final result = await userService.getUser('123');
     
     // Assert
     expect(result.isLeft(), true);
   });
   ```

3. Coverage:
   - All public methods
   - Success and failure cases
   - Edge cases (null, empty, exceptions)

4. Use `package:checks` for assertions (see @pubspec.yaml)

5. Run: `flutter test test/features/user/services/user_service_test.dart`

Reference test patterns from @test/features/todos/services/todo_service_test.dart
```

**Key Patterns Used:**
- Specifies Arrange-Act-Assert structure
- Demands both success/failure test cases
- References mocktail for mocking
- Specifies checks package usage
- Runs single test file for speed

**Expected:** Comprehensive test suite with proper mocking and coverage.

---

## **11. Code Generation Trigger**

### ❌ Poor Prompt:
```
"run build runner"
```

### ✅ Effective Prompt:
```
Context: After generating models in @lib/features/{{feature}}/data/models/, run code generation

Task: Execute in terminal:
```bash
cd {{project_root}}
dart run build_runner watch --delete-conflicting-outputs
```

Monitor output for errors. If errors occur:
1. Check @lib/features/{{feature}}/data/models/{{feature}}_model.dart for syntax
2. Verify all @freezed classes have factory constructors
3. Ensure json_serializable annotations are correct

Then generate documentation for models in @lib/features/{{feature}}/data/models/ using dart doc style.

Reference @docs/code_generation_troubleshooting.md if issues persist.
```

**Key Patterns Used:**
- Executes command directly (YOLO mode)
- Specifies watch mode for development
- Includes error debugging steps
- References troubleshooting docs
- Demands dart doc generation

**Expected:** Successful code generation with auto-fix attempts.

---

## **12. Firebase Integration**

### ❌ Poor Prompt:
```
"add firebase auth"
```

### ✅ Effective Prompt:
```
Context: Setup Firebase Authentication with Riverpod

Task: Implement in @lib/features/auth/firebase/:

1. Add dependencies to @pubspec.yaml:
   ```yaml
   firebase_core: ^2.0.0
   firebase_auth: ^4.0.0
   cloud_firestore: ^4.0.0
   ```

2. Create Firebase initialization @lib/core/firebase/firebase_options.dart:
   - Use flutterfire_cli to generate (show command)
   - Add platforms: android, ios, web

3. Create auth service @lib/features/auth/firebase/services/firebase_auth_service.dart:
   - Implement IAuthRepository
   - Methods: signIn, signUp, signOut, getCurrentUser
   - Handle FirebaseAuthException → AuthFailure

4. Update @lib/main.dart:
   - Wrap with `Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform)`
   - Add Firebase Emulator config for development

5. Create FlutterFire providers @lib/features/auth/firebase/providers/firebase_providers.dart:
   ```dart
   final firebaseAuthProvider = Provider<FirebaseAuth>((ref) => FirebaseAuth.instance);
   ```

6. Test with Firebase Emulator Suite

Reference Firebase setup docs and existing auth interface @lib/features/auth/domain/repositories/i_auth_repository.dart
```

**Key Patterns Used:**
- Specifies exact Firebase packages
- Shows Firebase initialization pattern
- References flutterfire_cli workflow
- Includes emulator configuration
- Wraps main() with Firebase init

**Expected:** Complete Firebase auth setup with proper error handling and emulator support.

---

## **Master Prompt: The "Do Everything" Pattern**

When you need a complete feature from scratch:

```
Context: Build complete {{feature_name}} feature from scratch

Task: Follow this exact sequence:

1. Scaffold feature structure (use Template #4)
2. Create API client if needed (use Template #5)
3. Implement repository with Riverpod (use Template #6)
4. Generate models with build_runner (use Template #11)
5. Create presentation layer with BLoC (use Template #4)
6. Add validation utilities (use Template #3)
7. Write comprehensive tests (use Template #10)
8. Add routing (use Template #1)
9. Update main.dart with providers
10. Run full test suite: `flutter test`
11. Run analysis: `flutter analyze`
12. Generate docs: `dart doc`

Execute in Agent mode with Max Mode enabled.
Review each file before proceeding to next step.
Stop at first error and request guidance.

Project context: @lib/features/ directory structure
```

**This prompt orchestrates all previous templates into a complete workflow.**

---

## **Quick Reference: Context Symbols**

| What | Cursor Syntax | Copilot Syntax |
|------|---------------|----------------|
| Single file | `@lib/main.dart` | `#file:lib/main.dart` |
| Directory | `@lib/features/auth/` | `#codebase:lib/features/auth` |
| Entire codebase | `@codebase` | `#codebase` |
| Terminal output | `@terminal` | `#terminal` |
| Git diff | `@git` | `#git` |
| Function | `@function:validateEmail` | Not supported |
| Symbol | `@UserRepository` | Not supported |

---

## **Your Action Plan**

1. **Today:** Create `.cursor/skills.md` with your project rules
2. **This Week:** Use Template #3 (validators) to practice structured prompts
3. **Next Feature:** Use Template #4 (complete feature scaffold)
4. **When Stuck:** Reference the "Poor vs Effective" examples to self-correct

**Stop writing prompts. Start filling in templates.**