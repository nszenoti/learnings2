
```dart
// ─────────────────────────────────────────────
// 1. app_colors.dart — all colors in one place
// ─────────────────────────────────────────────
class AppColors {
  // Light palette
  static const lightBackground = Color(0xFFFFFFFF);
  static const lightSurface    = Color(0xFFF5F5F5);
  static const lightPrimary    = Color(0xFF6200EE);
  static const lightOnPrimary  = Color(0xFFFFFFFF);
  static const lightText       = Color(0xFF1A1A1A);

  // Dark palette
  static const darkBackground  = Color(0xFF121212);
  static const darkSurface     = Color(0xFF1E1E1E);
  static const darkPrimary     = Color(0xFFBB86FC);
  static const darkOnPrimary   = Color(0xFF000000);
  static const darkText        = Color(0xFFE0E0E0);
}


// ─────────────────────────────────────────────
// 2. app_theme.dart — define both themes once
// ─────────────────────────────────────────────
import 'package:flutter/material.dart';

class AppTheme {
  static ThemeData get light => ThemeData(
    brightness: Brightness.light,
    colorScheme: const ColorScheme.light(
      primary:    AppColors.lightPrimary,
      onPrimary:  AppColors.lightOnPrimary,
      surface:    AppColors.lightSurface,
      onSurface:  AppColors.lightText,
    ),
    scaffoldBackgroundColor: AppColors.lightBackground,

    // Define component themes so widgets auto-adapt
    appBarTheme: const AppBarTheme(
      backgroundColor: AppColors.lightPrimary,
      foregroundColor: AppColors.lightOnPrimary,
      elevation: 0,
    ),
    cardTheme: CardTheme(
      color: AppColors.lightSurface,
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
    ),
    textTheme: const TextTheme(
      bodyLarge:  TextStyle(color: AppColors.lightText, fontSize: 16),
      titleLarge: TextStyle(color: AppColors.lightText, fontSize: 20, fontWeight: FontWeight.bold),
    ),
    elevatedButtonTheme: ElevatedButtonThemeData(
      style: ElevatedButton.styleFrom(
        backgroundColor: AppColors.lightPrimary,
        foregroundColor: AppColors.lightOnPrimary,
      ),
    ),
  );

  static ThemeData get dark => ThemeData(
    brightness: Brightness.dark,
    colorScheme: const ColorScheme.dark(
      primary:    AppColors.darkPrimary,
      onPrimary:  AppColors.darkOnPrimary,
      surface:    AppColors.darkSurface,
      onSurface:  AppColors.darkText,
    ),
    scaffoldBackgroundColor: AppColors.darkBackground,

    appBarTheme: const AppBarTheme(
      backgroundColor: AppColors.darkSurface,
      foregroundColor: AppColors.darkText,
      elevation: 0,
    ),
    cardTheme: CardTheme(
      color: AppColors.darkSurface,
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
    ),
    textTheme: const TextTheme(
      bodyLarge:  TextStyle(color: AppColors.darkText, fontSize: 16),
      titleLarge: TextStyle(color: AppColors.darkText, fontSize: 20, fontWeight: FontWeight.bold),
    ),
    elevatedButtonTheme: ElevatedButtonThemeData(
      style: ElevatedButton.styleFrom(
        backgroundColor: AppColors.darkPrimary,
        foregroundColor: AppColors.darkOnPrimary,
      ),
    ),
  );
}


// ─────────────────────────────────────────────
// 3. theme_notifier.dart — toggle with Provider
// ─────────────────────────────────────────────
import 'package:flutter/material.dart';

class ThemeNotifier extends ChangeNotifier {
  ThemeMode _mode = ThemeMode.system; // respects device setting by default

  ThemeMode get mode => _mode;

  void setLight()  => _set(ThemeMode.light);
  void setDark()   => _set(ThemeMode.dark);
  void setSystem() => _set(ThemeMode.system);

  void toggle() =>
    _set(_mode == ThemeMode.dark ? ThemeMode.light : ThemeMode.dark);

  void _set(ThemeMode m) {
    _mode = m;
    notifyListeners();
  }
}


// ─────────────────────────────────────────────
// 4. main.dart — wire it all together
// ─────────────────────────────────────────────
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
  Widget build(BuildContext ctx) {
    final themeNotifier = ctx.watch<ThemeNotifier>();

    return MaterialApp(
      title: 'My App',
      theme:      AppTheme.light,   // ← light theme
      darkTheme:  AppTheme.dark,    // ← dark theme
      themeMode:  themeNotifier.mode, // ← controlled here, ONCE
      home: const HomePage(),
    );
  }
}


// ─────────────────────────────────────────────
// 5. Usage in widgets — NO dark mode checks!
// ─────────────────────────────────────────────

// ✅ CORRECT — just use Theme/ColorScheme, it auto-adapts
class MyCard extends StatelessWidget {
  @override
  Widget build(BuildContext ctx) {
    final colors = Theme.of(ctx).colorScheme;
    final text   = Theme.of(ctx).textTheme;

    return Card(  // CardTheme handles bg color automatically
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(children: [
          Text('Title', style: text.titleLarge),
          Text('Body',  style: text.bodyLarge),
          ElevatedButton(   // ElevatedButtonTheme handles colors
            onPressed: () {},
            child: const Text('Press me'),
          ),
          // Access specific color from scheme
          Icon(Icons.star, color: colors.primary),
        ]),
      ),
    );
  }
}

// Toggle button — only place you ever "check" the mode
class ThemeToggleButton extends StatelessWidget {
  @override
  Widget build(BuildContext ctx) {
    final notifier = ctx.read<ThemeNotifier>();
    return IconButton(
      icon: const Icon(Icons.brightness_6),
      onPressed: notifier.toggle,
    );
  }
}

// ❌ WRONG — don't do this in your widgets
// if (Theme.of(context).brightness == Brightness.dark) {
//   return darkColor;
// } else {
//   return lightColor;
// }
```