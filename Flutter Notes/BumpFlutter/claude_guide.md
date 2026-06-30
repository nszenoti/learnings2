
# Flutter Version Bump — Complete Upgrade Guide
> Covers: patch bumps, minor bumps, major bumps, dependency management, Android/iOS platform changes, and everything you must not miss.

---

## 🗂️ Understanding the Upgrade Types

| Type | Example | Risk | Effort |
|---|---|---|---|
| **Patch** | 3.27.0 → 3.27.4 | Very low | Minutes |
| **Minor** | 3.27 → 3.29 | Medium | Hours |
| **Major** | 3.27 → 3.35+ | High | Hours–Days |

Flutter follows **MAJOR.MINOR.PATCH** in the SDK, and so does pub versioning in `pubspec.yaml`.

---

## ✅ Phase 1: Before You Touch Anything

### 1.1 Snapshot your current state
```bash
# Confirm current versions
flutter --version
dart --version
flutter pub deps

# Commit everything — create a clean restore point
git add .
git commit -m "chore: pre-upgrade snapshot (Flutter x.x.x)"
git checkout -b feat/flutter-upgrade   # work on a branch!
```

### 1.2 Read the release notes FIRST
- Flutter breaking changes index: https://docs.flutter.dev/release/breaking-changes
- Look up every release between your current and target version — not just the target.
- For 3.27 → 3.35, you cross 3.29 and 3.32, each with their own breaking changes.

### 1.3 Audit your outdated packages before upgrading Flutter
```bash
flutter pub outdated
```
This gives a table: **current / upgradable / resolvable / latest**. Screenshot or save it — it becomes your checklist.

---

## ⬆️ Phase 2: Upgrade Flutter SDK

### Option A — Direct upgrade (recommended for most)
```bash
flutter upgrade           # upgrades to latest stable on your channel
flutter --version         # confirm the new version
```

### Option B — FVM (Flutter Version Manager) — best practice for teams
```bash
fvm install 3.35.0
fvm use 3.35.0
fvm flutter --version
```
FVM lets you pin SDK versions per project and switch instantly. Worth adopting.

### Option C — Specific version without FVM
Download from https://docs.flutter.dev/release/archive, extract, and update your PATH.

---

## 📦 Phase 3: Dependency Upgrades

This is the part most developers rush and regret.

### 3.1 The three `pub upgrade` commands — know the difference

**1. Safe in-range upgrade (same major)**
```bash
flutter pub upgrade
```
Only updates packages within their existing version constraint (the `^` range). This is the safest update. Do this first.

**2. Check what's outdated**
```bash
flutter pub outdated
```

**3. Major version upgrade (breaking changes possible)**
```bash
flutter pub upgrade --major-versions
```
This rewrites `pubspec.yaml` constraints to accept new major versions. **Review the diff carefully** before committing. Each package with a major bump may have its own migration guide.

### 3.2 The `pubspec.yaml` constraint styles

| Style | Example | Meaning |
|---|---|---|
| Exact | `1.2.3` | Locked. Never auto-updates. |
| Caret (default) | `^1.2.3` | `>=1.2.3 <2.0.0` — safe minor/patch |
| Range | `>=1.2.0 <2.0.0` | Explicit range |
| Any | `any` | ⚠️ Never use in production |

**Best practice:** Use `^` for most packages. Use exact pins only in CI environments where you need 100% reproducibility.

### 3.3 Handling conflict errors

When `pub get` fails with a version conflict:

```
Because app depends on package_a >=1.0.0 and package_b >=2.0.0 which requires package_a <1.0.0...
```

**Resolution steps (in order):**
1. Check if a newer version of the conflicting package resolves it.
2. Use `dependency_overrides` as a temporary fix:
   ```yaml
   dependency_overrides:
     some_package: ^2.1.0
   ```
   ⚠️ This is a **temporary escape hatch only** — you are overriding transitive dependency resolution. Remove it once packages are properly updated.
3. If a package is abandoned, find an actively maintained fork or alternative.
4. As a last resort: fork the package and adjust its constraints.

### 3.4 Run `flutter fix` after upgrading
```bash
dart fix --dry-run    # see what will change
dart fix --apply      # auto-migrate deprecated APIs
```
This handles many API deprecation migrations automatically. Always run this.

---

## 🤖 Phase 4: Android Platform Changes

This is where most upgrade pain lives.

### 4.1 Gradle + AGP + Kotlin version matrix

When you upgrade Flutter, check the required toolchain versions:

| Flutter | Gradle | AGP | Kotlin |
|---|---|---|---|
| 3.27 | ~8.3 | ~8.3 | 1.9.x |
| 3.29 | ~8.10.2 | ~8.7.0 | 2.0.21 |
| 3.35 | ~8.10.2–8.11.1 | ~8.9.1 | 2.0.x |

Update `android/gradle/wrapper/gradle-wrapper.properties`:
```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-8.11.1-all.zip
```

Update `android/settings.gradle`:
```groovy
id "com.android.application" version "8.9.1" apply false
id 'org.jetbrains.kotlin.android' version '2.0.21' apply false
```

### 4.2 Kotlin 2.0+ requires an extra plugin (for 3.29+)

In `android/app/build.gradle`, add under `plugins`:
```groovy
id "org.jetbrains.kotlin.plugin.compose" version "2.0.21"
```

### 4.3 Groovy `.gradle` vs Kotlin `.gradle.kts` (3.29+)

**You do NOT need to migrate.** Groovy files still work perfectly with Flutter 3.29+. New projects default to `.kts` but old projects are untouched. Migrate only if you choose to — it's optional.

If you do migrate to `.kts`, key syntax differences:
- `=` assignment instead of space: `compileSdk = 35` not `compileSdk 35`
- Double-quotes everywhere: `"string"` not `'string'`
- `id("plugin.id")` not `id 'plugin.id'`

### 4.4 Android SDK version targets
```groovy
// app/build.gradle
android {
    compileSdk = 35       // update to latest
    defaultConfig {
        minSdk = 21       // keep your minimum
        targetSdk = 35    // match compileSdk
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions {
        jvmTarget = JavaVersion.VERSION_17.toString()
    }
}
```

### 4.5 Use AGP Upgrade Assistant

In Android Studio:
> **Tools → AGP Upgrade Assistant** → select your target AGP version

This automatically migrates most Gradle file changes.

### 4.6 3.35-specific: `abiFilters` change

Flutter 3.35 automatically sets `abiFilters` to exclude x86. If you had custom `abiFilters`, this may break your build. Fix:
```groovy
android {
    buildTypes {
        release {
            ndk.abiFilters.clear()
            // add your custom filters here
        }
    }
}
```

### 4.7 Nuclear option — recreate Android folder
If Gradle issues are too entangled:
```bash
git add . && git commit -m "pre-android-recreate"
rm -rf android
flutter create . --platforms android --org com.yourorgname
git diff android    # review all changes
# manually re-apply your custom settings
```

---

## 🍎 Phase 5: iOS Platform Changes

### 5.1 Update minimum iOS version
```ruby
# ios/Podfile
platform :ios, '13.0'   # Flutter 3.29+ recommends 13.0 minimum
```

### 5.2 Update CocoaPods
```bash
cd ios
pod repo update
pod install --repo-update
```

### 5.3 Xcode compatibility
- Check that your Xcode version supports the iOS SDK required by the new Flutter.
- Run `flutter doctor` to spot mismatches.

---

## 🧹 Phase 6: Clean & Verify

After all changes:

```bash
# Full clean
flutter clean
flutter pub get

# Clear Dart tool cache if pub get still fails
dart pub cache clean    # or: rm -rf ~/.pub-cache

# Verify doctor is happy
flutter doctor -v

# Test build on all platforms
flutter build apk --debug
flutter build ios --debug --no-codesign
flutter build web     # if applicable

# Run your tests
flutter test
```

---

## 🔍 Phase 7: Key Things to Check in Your Code

After `dart fix --apply`, manually check:

- **Theme/Material 3 changes** (big in 3.35): `AppBarTheme`, `InputDecorationTheme`, `BottomAppBarTheme` all changed to data-oriented classes.
- **Radio widget redesign** (3.35): `groupValue` and `onChanged` deprecated. Migrate to `RadioGroup`.
- **Form widget** (3.35): `Form` can no longer be used directly as a sliver.
- **Deprecated APIs**: run `flutter analyze` and fix all warnings, not just errors. Today's warnings become tomorrow's compile errors.

```bash
flutter analyze
```

---

## 🔄 The Full Upgrade Checklist

```
PRE-UPGRADE
  [ ] git commit clean snapshot
  [ ] Create a dedicated branch
  [ ] Read ALL breaking change notes between old and new version
  [ ] Run flutter pub outdated — save the output

FLUTTER SDK
  [ ] flutter upgrade (or fvm use X.X.X)
  [ ] flutter --version confirms new version

DEPENDENCIES
  [ ] flutter pub get
  [ ] flutter pub upgrade  (safe in-range)
  [ ] flutter pub outdated  (review remaining gaps)
  [ ] flutter pub upgrade --major-versions  (only if needed, review diff!)
  [ ] Resolve any version conflicts (overrides as last resort)

DART FIXES
  [ ] dart fix --dry-run
  [ ] dart fix --apply
  [ ] flutter analyze (fix all warnings)

ANDROID
  [ ] Update gradle-wrapper.properties (Gradle version)
  [ ] Update AGP version in settings.gradle
  [ ] Update Kotlin version in settings.gradle
  [ ] Add kotlin.plugin.compose if on Kotlin 2.0+ (3.29+)
  [ ] Update compileSdk / targetSdk / minSdk
  [ ] Confirm Java 17 in compileOptions + kotlinOptions
  [ ] Run AGP Upgrade Assistant in Android Studio
  [ ] Check custom abiFilters (3.35+)
  [ ] flutter build apk

iOS
  [ ] Update Podfile platform version
  [ ] pod install --repo-update
  [ ] flutter build ios --no-codesign

VALIDATION
  [ ] flutter doctor -v (no errors)
  [ ] flutter clean && flutter pub get
  [ ] Run full test suite: flutter test
  [ ] Manual smoke test on both Android and iOS
  [ ] Test release builds (not just debug)

WRAP UP
  [ ] Remove any temporary dependency_overrides
  [ ] Commit final state
  [ ] Update README with new Flutter version requirement
```

---

## 💡 Pro Tips

- **Never upgrade Flutter in the middle of a sprint.** Allocate dedicated time.
- **Test release builds**, not just debug. Debug bypasses many optimizations and some issues only surface in release mode.
- **Upgrade dependencies incrementally** — don't run `--major-versions` on everything at once if you have 30+ packages. Group them.
- **Check pub.dev for each major-bumped package's changelog.** Don't assume `pub upgrade --major-versions` is safe without reading what changed.
- **CI should lock the Flutter version** via FVM or `fvm_config.json` / `.tool-versions` / `flutter.fvmrc`. This prevents the "works on my machine" problem.
- **`pubspec.lock` must be committed** in apps (not packages). It ensures reproducible builds across machines.
- If you ever need to roll back: `git stash` or switch branches — that's exactly why you branched first.