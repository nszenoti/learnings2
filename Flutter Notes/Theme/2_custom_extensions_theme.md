
```dart
// ─────────────────────────────────────────────────────────
// 1. app_theme_extension.dart
//    Define YOUR own named tokens — as many as you want
// ─────────────────────────────────────────────────────────
import 'package:flutter/material.dart';

class AppThemeExtension extends ThemeExtension<AppThemeExtension> {
  // Your own naming — not tied to Flutter's naming at all
  final Color cardBorder;
  final Color tagBackground;
  final Color tagText;
  final Color successBanner;
  final Color warningBanner;
  final Color dangerBanner;
  final Color shimmerBase;
  final Color shimmerHighlight;
  final Color bottomNavSelected;
  final Color bottomNavUnselected;
  final Color inputFocusBorder;
  final Color inputErrorBorder;
  final Color dividerSubtle;
  final TextStyle labelBold;
  final TextStyle captionMuted;
  final TextStyle priceTag;

  const AppThemeExtension({
    required this.cardBorder,
    required this.tagBackground,
    required this.tagText,
    required this.successBanner,
    required this.warningBanner,
    required this.dangerBanner,
    required this.shimmerBase,
    required this.shimmerHighlight,
    required this.bottomNavSelected,
    required this.bottomNavUnselected,
    required this.inputFocusBorder,
    required this.inputErrorBorder,
    required this.dividerSubtle,
    required this.labelBold,
    required this.captionMuted,
    required this.priceTag,
  });

  // ── Light values ──────────────────────────────────────
  static const light = AppThemeExtension(
    cardBorder:           Color(0xFFE0E0E0),
    tagBackground:        Color(0xFFEDE7F6),
    tagText:              Color(0xFF6200EE),
    successBanner:        Color(0xFFE8F5E9),
    warningBanner:        Color(0xFFFFF8E1),
    dangerBanner:         Color(0xFFFFEBEE),
    shimmerBase:          Color(0xFFEEEEEE),
    shimmerHighlight:     Color(0xFFF5F5F5),
    bottomNavSelected:    Color(0xFF6200EE),
    bottomNavUnselected:  Color(0xFF9E9E9E),
    inputFocusBorder:     Color(0xFF6200EE),
    inputErrorBorder:     Color(0xFFB00020),
    dividerSubtle:        Color(0xFFF0F0F0),
    labelBold:            TextStyle(fontSize: 13, fontWeight: FontWeight.w700, color: Color(0xFF1A1A1A)),
    captionMuted:         TextStyle(fontSize: 11, color: Color(0xFF9E9E9E)),
    priceTag:             TextStyle(fontSize: 18, fontWeight: FontWeight.w800, color: Color(0xFF6200EE)),
  );

  // ── Dark values ───────────────────────────────────────
  static const dark = AppThemeExtension(
    cardBorder:           Color(0xFF2C2C2C),
    tagBackground:        Color(0xFF3A2F4A),
    tagText:              Color(0xFFBB86FC),
    successBanner:        Color(0xFF1B3A1F),
    warningBanner:        Color(0xFF3A2F00),
    dangerBanner:         Color(0xFF3A1A1A),
    shimmerBase:          Color(0xFF2A2A2A),
    shimmerHighlight:     Color(0xFF3A3A3A),
    bottomNavSelected:    Color(0xFFBB86FC),
    bottomNavUnselected:  Color(0xFF616161),
    inputFocusBorder:     Color(0xFFBB86FC),
    inputErrorBorder:     Color(0xFFCF6679),
    dividerSubtle:        Color(0xFF2A2A2A),
    labelBold:            TextStyle(fontSize: 13, fontWeight: FontWeight.w700, color: Color(0xFFE0E0E0)),
    captionMuted:         TextStyle(fontSize: 11, color: Color(0xFF757575)),
    priceTag:             TextStyle(fontSize: 18, fontWeight: FontWeight.w800, color: Color(0xFFBB86FC)),
  );

  // ── Required overrides ────────────────────────────────

  // Flutter calls this when switching themes — lerp animates between values
  @override
  AppThemeExtension lerp(AppThemeExtension? other, double t) {
    if (other == null) return this;
    return AppThemeExtension(
      cardBorder:          Color.lerp(cardBorder, other.cardBorder, t)!,
      tagBackground:       Color.lerp(tagBackground, other.tagBackground, t)!,
      tagText:             Color.lerp(tagText, other.tagText, t)!,
      successBanner:       Color.lerp(successBanner, other.successBanner, t)!,
      warningBanner:       Color.lerp(warningBanner, other.warningBanner, t)!,
      dangerBanner:        Color.lerp(dangerBanner, other.dangerBanner, t)!,
      shimmerBase:         Color.lerp(shimmerBase, other.shimmerBase, t)!,
      shimmerHighlight:    Color.lerp(shimmerHighlight, other.shimmerHighlight, t)!,
      bottomNavSelected:   Color.lerp(bottomNavSelected, other.bottomNavSelected, t)!,
      bottomNavUnselected: Color.lerp(bottomNavUnselected, other.bottomNavUnselected, t)!,
      inputFocusBorder:    Color.lerp(inputFocusBorder, other.inputFocusBorder, t)!,
      inputErrorBorder:    Color.lerp(inputErrorBorder, other.inputErrorBorder, t)!,
      dividerSubtle:       Color.lerp(dividerSubtle, other.dividerSubtle, t)!,
      labelBold:           TextStyle.lerp(labelBold, other.labelBold, t)!,
      captionMuted:        TextStyle.lerp(captionMuted, other.captionMuted, t)!,
      priceTag:            TextStyle.lerp(priceTag, other.priceTag, t)!,
    );
  }

  @override
  AppThemeExtension copyWith({
    Color? cardBorder,
    Color? tagBackground,
    // ... rest of fields
  }) {
    return AppThemeExtension(
      cardBorder:          cardBorder          ?? this.cardBorder,
      tagBackground:       tagBackground       ?? this.tagBackground,
      tagText:             tagText,
      successBanner:       successBanner,
      warningBanner:       warningBanner,
      dangerBanner:        dangerBanner,
      shimmerBase:         shimmerBase,
      shimmerHighlight:    shimmerHighlight,
      bottomNavSelected:   bottomNavSelected,
      bottomNavUnselected: bottomNavUnselected,
      inputFocusBorder:    inputFocusBorder,
      inputErrorBorder:    inputErrorBorder,
      dividerSubtle:       dividerSubtle,
      labelBold:           labelBold,
      captionMuted:        captionMuted,
      priceTag:            priceTag,
    );
  }
}


// ─────────────────────────────────────────────────────────
// 2. Attach it to ThemeData in app_theme.dart
// ─────────────────────────────────────────────────────────
class AppTheme {
  static ThemeData get light => ThemeData(
    brightness: Brightness.light,
    // ... your normal ThemeData stuff ...
    extensions: const [
      AppThemeExtension.light,   // 👈 plugged in here
    ],
  );

  static ThemeData get dark => ThemeData(
    brightness: Brightness.dark,
    // ... your normal ThemeData stuff ...
    extensions: const [
      AppThemeExtension.dark,    // 👈 plugged in here
    ],
  );
}


// ─────────────────────────────────────────────────────────
// 3. Clean access helper — optional but recommended
//    Avoids verbose Theme.of(ctx).extension<...>()! everywhere
// ─────────────────────────────────────────────────────────
extension AppThemeContext on BuildContext {
  AppThemeExtension get appTheme =>
      Theme.of(this).extension<AppThemeExtension>()!;
}


// ─────────────────────────────────────────────────────────
// 4. Usage in widgets — clean, no if/else, no dark checks
// ─────────────────────────────────────────────────────────
class ProductCard extends StatelessWidget {
  @override
  Widget build(BuildContext ctx) {
    final t = ctx.appTheme;   // 👈 your tokens, your names

    return Container(
      decoration: BoxDecoration(
        border: Border.all(color: t.cardBorder),
        borderRadius: BorderRadius.circular(12),
      ),
      child: Column(children: [
        // Tag chip
        Container(
          color: t.tagBackground,
          child: Text('Sale', style: TextStyle(color: t.tagText)),
        ),
        // Price
        Text('\$49.99', style: t.priceTag),
        // Caption
        Text('Limited stock', style: t.captionMuted),
        // Success banner
        Container(
          color: t.successBanner,
          child: Text('In stock', style: t.labelBold),
        ),
      ]),
    );
  }
}
```