
# Flutter Light/Dark Theme — Complete Practical Guide

---

## 1. Folder Structure

```
lib/
├── core/
│   └── theme/
│       ├── app_colors.dart          # Raw color constants
│       ├── app_theme_extension.dart # Your custom tokens (ThemeExtension)
│       ├── app_theme.dart           # ThemeData (light + dark)
│       ├── theme_notifier.dart      # ThemeMode state (ChangeNotifier)
│       └── theme_context.dart       # BuildContext extension helper
└── main.dart
```

Keep all theme files under `core/theme/`. Nothing outside this folder should define colors or text styles directly.

---

## 2. Step 1 — Raw Colors (`app_colors.dart`)

This file holds **only constants**. No logic, no Flutter widgets.

```dart
import 'package:flutter/material.dart';

class AppColors {
  AppColors._(); // prevent instantiation

  // ── Light ──────────────────────────
  static const lightBackground  = Color(0xFFFFFFFF);
  static const lightSurface     = Color(0xFFF5F5F5);
  static const lightPrimary     = Color(0xFF6200EE);
  static const lightOnPrimary   = Color(0xFFFFFFFF);
  static const lightText        = Color(0xFF1A1A1A);
  static const lightMutedText   = Color(0xFF9E9E9E);

  // ── Dark ───────────────────────────
  static const darkBackground   = Color(0xFF121212);
  static const darkSurface      = Color(0xFF1E1E1E);
  static const darkPrimary      = Color(0xFFBB86FC);
  static const darkOnPrimary    = Color(0xFF000000);
  static const darkText         = Color(0xFFE0E0E0);
  static const darkMutedText    = Color(0xFF757575);

  // ── Semantic (same in both) ─────────
  static const error            = Color(0xFFB00020);
  static const success          = Color(0xFF2E7D32);
  static const warning          = Color(0xFFF9A825);
}
```

> **Rule:** Never use `Color(0xFF...)` directly in widgets. Always reference `AppColors`.

---

## 3. Step 2 — Custom Tokens (`app_theme_extension.dart`)

Use `ThemeExtension` for every token Flutter's `ThemeData` doesn't cover natively.

```dart
import 'package:flutter/material.dart';
import 'app_colors.dart';

class AppThemeExtension extends ThemeExtension<AppThemeExtension> {
  // Your own names — unlimited
  final Color tagBackground;
  final Color tagText;
  final Color successBanner;
  final Color warningBanner;
  final Color dangerBanner;
  final Color shimmerBase;
  final Color shimmerHighlight;
  final Color cardBorder;
  final Color bottomNavSelected;
  final Color bottomNavUnselected;
  final Color inputFocusBorder;
  final Color dividerSubtle;
  final TextStyle labelBold;
  final TextStyle captionMuted;
  final TextStyle priceTag;

  const AppThemeExtension({
    required this.tagBackground,
    required this.tagText,
    required this.successBanner,
    required this.warningBanner,
    required this.dangerBanner,
    required this.shimmerBase,
    required this.shimmerHighlight,
    required this.cardBorder,
    required this.bottomNavSelected,
    required this.bottomNavUnselected,
    required this.inputFocusBorder,
    required this.dividerSubtle,
    required this.labelBold,
    required this.captionMuted,
    required this.priceTag,
  });

  // ── Light ──────────────────────────────────────────────
  static const light = AppThemeExtension(
    tagBackground:        Color(0xFFEDE7F6),
    tagText:              AppColors.lightPrimary,
    successBanner:        Color(0xFFE8F5E9),
    warningBanner:        Color(0xFFFFF8E1),
    dangerBanner:         Color(0xFFFFEBEE),
    shimmerBase:          Color(0xFFEEEEEE),
    shimmerHighlight:     Color(0xFFF5F5F5),
    cardBorder:           Color(0xFFE0E0E0),
    bottomNavSelected:    AppColors.lightPrimary,
    bottomNavUnselected:  AppColors.lightMutedText,
    inputFocusBorder:     AppColors.lightPrimary,
    dividerSubtle:        Color(0xFFF0F0F0),
    labelBold:  TextStyle(fontSize: 13, fontWeight: FontWeight.w700, color: AppColors.lightText),
    captionMuted: TextStyle(fontSize: 11, color: AppColors.lightMutedText),
    priceTag:   TextStyle(fontSize: 18, fontWeight: FontWeight.w800, color: AppColors.lightPrimary),
  );

  // ── Dark ───────────────────────────────────────────────
  static const dark = AppThemeExtension(
    tagBackground:        Color(0xFF3A2F4A),
    tagText:              AppColors.darkPrimary,
    successBanner:        Color(0xFF1B3A1F),
    warningBanner:        Color(0xFF3A2F00),
    dangerBanner:         Color(0xFF3A1A1A),
    shimmerBase:          Color(0xFF2A2A2A),
    shimmerHighlight:     Color(0xFF3A3A3A),
    cardBorder:           Color(0xFF2C2C2C),
    bottomNavSelected:    AppColors.darkPrimary,
    bottomNavUnselected:  AppColors.darkMutedText,
    inputFocusBorder:     AppColors.darkPrimary,
    dividerSubtle:        Color(0xFF2A2A2A),
    labelBold:  TextStyle(fontSize: 13, fontWeight: FontWeight.w700, color: AppColors.darkText),
    captionMuted: TextStyle(fontSize: 11, color: AppColors.darkMutedText),
    priceTag:   TextStyle(fontSize: 18, fontWeight: FontWeight.w800, color: AppColors.darkPrimary),
  );

  // ── Required overrides ─────────────────────────────────
  @override
  AppThemeExtension lerp(AppThemeExtension? other, double t) {
    if (other == null) return this;
    return AppThemeExtension(
      tagBackground:       Color.lerp(tagBackground, other.tagBackground, t)!,
      tagText:             Color.lerp(tagText, other.tagText, t)!,
      successBanner:       Color.lerp(successBanner, other.successBanner, t)!,
      warningBanner:       Color.lerp(warningBanner, other.warningBanner, t)!,
      dangerBanner:        Color.lerp(dangerBanner, other.dangerBanner, t)!,
      shimmerBase:         Color.lerp(shimmerBase, other.shimmerBase, t)!,
      shimmerHighlight:    Color.lerp(shimmerHighlight, other.shimmerHighlight, t)!,
      cardBorder:          Color.lerp(cardBorder, other.cardBorder, t)!,
      bottomNavSelected:   Color.lerp(bottomNavSelected, other.bottomNavSelected, t)!,
      bottomNavUnselected: Color.lerp(bottomNavUnselected, other.bottomNavUnselected, t)!,
      inputFocusBorder:    Color.lerp(inputFocusBorder, other.inputFocusBorder, t)!,
      dividerSubtle:       Color.lerp(dividerSubtle, other.dividerSubtle, t)!,
      labelBold:           TextStyle.lerp(labelBold, other.labelBold, t)!,
      captionMuted:        TextStyle.lerp(captionMuted, other.captionMuted, t)!,
      priceTag:            TextStyle.lerp(priceTag, other.priceTag, t)!,
    );
  }

  @override
  AppThemeExtension copyWith({
    Color? tagBackground, Color? tagText,
    Color? successBanner, Color? warningBanner, Color? dangerBanner,
    Color? shimmerBase, Color? shimmerHighlight,
    Color? cardBorder, Color? bottomNavSelected, Color? bottomNavUnselected,
    Color? inputFocusBorder, Color? dividerSubtle,
    TextStyle? labelBold, TextStyle? captionMuted, TextStyle? priceTag,
  }) {
    return AppThemeExtension(
      tagBackground:       tagBackground       ?? this.tagBackground,
      tagText:             tagText             ?? this.tagText,
      successBanner:       successBanner       ?? this.successBanner,
      warningBanner:       warningBanner       ?? this.warningBanner,
      dangerBanner:        dangerBanner        ?? this.dangerBanner,
      shimmerBase:         shimmerBase         ?? this.shimmerBase,
      shimmerHighlight:    shimmerHighlight    ?? this.shimmerHighlight,
      cardBorder:          cardBorder          ?? this.cardBorder,
      bottomNavSelected:   bottomNavSelected   ?? this.bottomNavSelected,
      bottomNavUnselected: bottomNavUnselected ?? this.bottomNavUnselected,
      inputFocusBorder:    inputFocusBorder    ?? this.inputFocusBorder,
      dividerSubtle:       dividerSubtle       ?? this.dividerSubtle,
      labelBold:           labelBold           ?? this.labelBold,
      captionMuted:        captionMuted        ?? this.captionMuted,
      priceTag:            priceTag            ?? this.priceTag,
    );
  }
}
```

---

## 4. Step 3 — ThemeData (`app_theme.dart`)

Wire Flutter's native component themes + your extension together.

```dart
import 'package:flutter/material.dart';
import 'app_colors.dart';
import 'app_theme_extension.dart';

class AppTheme {
  AppTheme._();

  static ThemeData get light => ThemeData(
    brightness: Brightness.light,
    colorScheme: const ColorScheme.light(
      primary:   AppColors.lightPrimary,
      onPrimary: AppColors.lightOnPrimary,
      surface:   AppColors.lightSurface,
      onSurface: AppColors.lightText,
      error:     AppColors.error,
    ),
    scaffoldBackgroundColor: AppColors.lightBackground,
    appBarTheme: const AppBarTheme(
      backgroundColor: AppColors.lightPrimary,
      foregroundColor: AppColors.lightOnPrimary,
      elevation: 0,
    ),
    cardTheme: CardTheme(
      color: AppColors.lightSurface,
      elevation: 1,
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
    ),
    extensions: const [AppThemeExtension.light],  // 👈 attach here
  );

  static ThemeData get dark => ThemeData(
    brightness: Brightness.dark,
    colorScheme: const ColorScheme.dark(
      primary:   AppColors.darkPrimary,
      onPrimary: AppColors.darkOnPrimary,
      surface:   AppColors.darkSurface,
      onSurface: AppColors.darkText,
      error:     AppColors.error,
    ),
    scaffoldBackgroundColor: AppColors.darkBackground,
    appBarTheme: const AppBarTheme(
      backgroundColor: AppColors.darkSurface,
      foregroundColor: AppColors.darkText,
      elevation: 0,
    ),
    cardTheme: CardTheme(
      color: AppColors.darkSurface,
      elevation: 0,
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
    ),
    extensions: const [AppThemeExtension.dark],   // 👈 attach here
  );
}
```

---

## 5. Step 4 — Theme Toggle (`theme_notifier.dart`)

```dart
import 'package:flutter/material.dart';

class ThemeNotifier extends ChangeNotifier {
  ThemeMode _mode = ThemeMode.system; // follows device by default

  ThemeMode get mode => _mode;
  bool get isDark => _mode == ThemeMode.dark;

  void toggle() => _set(isDark ? ThemeMode.light : ThemeMode.dark);
  void setLight()  => _set(ThemeMode.light);
  void setDark()   => _set(ThemeMode.dark);
  void setSystem() => _set(ThemeMode.system);

  void _set(ThemeMode m) {
    if (_mode == m) return;
    _mode = m;
    notifyListeners();
  }
}
```

> **Tip:** Persist the user's preference using `SharedPreferences` — save on `_set()`, load on app start.

---

## 6. Step 5 — Context Helper (`theme_context.dart`)

Eliminates verbose access everywhere.

```dart
import 'package:flutter/material.dart';
import 'app_theme_extension.dart';

extension AppThemeContext on BuildContext {
  // Your custom tokens
  AppThemeExtension get appTheme =>
      Theme.of(this).extension<AppThemeExtension>()!;

  // Flutter's native scheme — also handy
  ColorScheme get colorScheme => Theme.of(this).colorScheme;
  TextTheme   get textTheme   => Theme.of(this).textTheme;
}
```

---

## 7. Step 6 — Wire up `main.dart`

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => ThemeNotifier(),
      child: const MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    final themeNotifier = context.watch<ThemeNotifier>();
    return MaterialApp(
      title: 'My App',
      theme:      AppTheme.light,
      darkTheme:  AppTheme.dark,
      themeMode:  themeNotifier.mode,  // ← only place ThemeMode is set
      home: const HomePage(),
    );
  }
}
```

---

## 8. Using It in Widgets

```dart
class ProductCard extends StatelessWidget {
  @override
  Widget build(BuildContext ctx) {
    final t  = ctx.appTheme;      // your custom tokens
    final cs = ctx.colorScheme;   // flutter native tokens

    return Container(
      decoration: BoxDecoration(
        color: cs.surface,
        border: Border.all(color: t.cardBorder),
        borderRadius: BorderRadius.circular(12),
      ),
      padding: const EdgeInsets.all(16),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          // Tag chip
          Container(
            padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 4),
            decoration: BoxDecoration(
              color: t.tagBackground,
              borderRadius: BorderRadius.circular(4),
            ),
            child: Text('New', style: TextStyle(color: t.tagText)),
          ),
          const SizedBox(height: 8),
          Text('\$49.99',       style: t.priceTag),
          Text('Limited stock', style: t.captionMuted),

          // Status banner
          Container(
            color: t.successBanner,
            padding: const EdgeInsets.all(8),
            child: Text('In stock', style: t.labelBold),
          ),
        ],
      ),
    );
  }
}

// Theme toggle button — the ONLY place you check current mode
class ThemeToggleButton extends StatelessWidget {
  @override
  Widget build(BuildContext ctx) {
    final notifier = ctx.watch<ThemeNotifier>();
    return IconButton(
      icon: Icon(notifier.isDark ? Icons.light_mode : Icons.dark_mode),
      onPressed: notifier.toggle,
    );
  }
}
```

---

## 9. Scaling — Split Extensions When It Grows

Once your tokens list gets large (20+), split into focused extensions:

```dart
// theme/extensions/
//   colors_extension.dart    → all color tokens
//   text_extension.dart      → all text styles
//   spacing_extension.dart   → padding, radius, sizing

extensions: const [
  AppColorsExtension.light,
  AppTextExtension.light,
  AppSpacingExtension.light,
]

// Access in widget
ctx.appColors.tagBackground
ctx.appText.priceTag
ctx.appSpacing.cardRadius
```

---

## 10. Do's and Don'ts

|✅ Do|❌ Don't|
|---|---|
|Define all colors in `AppColors`|Hardcode `Color(0xFF...)` in widgets|
|Use `ThemeExtension` for custom tokens|Use `if (isDark)` checks in widgets|
|Use `ctx.appTheme.xyz` in widgets|Call `Theme.of(ctx).brightness` in UI|
|Set `ThemeMode` only in `MaterialApp`|Manage theme state in individual widgets|
|Use `lerp()` for smooth transitions|Skip `lerp()` — you'll lose animations|
|Use `ThemeMode.system` as default|Force light/dark without user consent|
|Split extensions when list grows large|Put 50 tokens in one extension|
|Persist choice via `SharedPreferences`|Reset to system theme on every app restart|

---

## 11. Quick Mental Model

```
AppColors          → raw palette (no Flutter, no logic)
      ↓
AppThemeExtension  → your named tokens (light + dark values)
      ↓
AppTheme           → ThemeData with extension attached
      ↓
ThemeNotifier      → holds ThemeMode, exposes toggle
      ↓
MaterialApp        → receives theme + themeMode, propagates down
      ↓
Widget             → ctx.appTheme.xyz  (zero if/else)
```

Every layer has one job. Nothing leaks into widgets.