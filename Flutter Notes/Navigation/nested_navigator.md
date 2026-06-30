
Yes, you are exactly right.

To handle the **Android Back Button** (and the Android System Swipe Gesture) correctly with a Nested Navigator, you must wrap the **Package Entry Widget** (the widget you push from the Host App) with `PopScope`.

Here is the precise structure you need.

### 1. The Structure

**Host App (Main)**
Pushes the package wrapper.
```dart
// In your Main App
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (_) => PackageNavigationWrapper(), // <--- The Entry Point
  ),
);
```

**Package Package (Nested Nav)**
Wraps the internal `Navigator` with `PopScope`.
```dart
class PackageNavigationWrapper extends StatelessWidget {
  // 1. Create a GlobalKey to access the inner Navigator's state
  final GlobalKey<NavigatorState> _innerNavigatorKey = GlobalKey<NavigatorState>();

  @override
  Widget build(BuildContext context) {
    // 2. Wrap with PopScope
    return PopScope(
      // IMPORTANT: Set to false to intercept the back event manually
      canPop: false, 
      
      onPopInvoked: (didPop) {
        // If already popped, do nothing
        if (didPop) return;

        // 3. Check if the INNER navigator has screens to pop
        if (_innerNavigatorKey.currentState?.canPop() == true) {
          // Pop the inner screen (Details -> Listing)
          _innerNavigatorKey.currentState?.pop();
        } else {
          // Inner stack is empty, pop the OUTER navigator (Package -> Home)
          Navigator.of(context).pop();
        }
      },
      
      child: Scaffold(
        body: Navigator(
          // 4. Assign the key to the inner Navigator
          key: _innerNavigatorKey,
          initialRoute: '/listing',
          onGenerateRoute: (settings) {
            // Your package routes (Listing, Details, etc.)
            // You can keep using MaterialPageRoute here as you found it works
            return MaterialPageRoute(
              builder: (_) => ListingScreen(), 
              settings: settings,
            );
          },
        ),
      ),
    );
  }
}
```

### 2. Why this works

1.  **Android Back Button / Android Swipe:** When pressed, Flutter looks for the nearest `PopScope`. It finds yours. Since `canPop` is `false`, it triggers `onPopInvoked`. Your logic checks if the inner stack has pages. If yes, it pops internally. If no, it manually pops the external route.
2.  **MaterialPageRoute:** You mentioned this works for swipe. This is likely because on **Android 10+**, the "Swipe Back" is a system gesture that triggers the same event as the Back Button (which `PopScope` catches). On **iOS**, the edge swipe is tied to the `PageRoute` animation.

### 3. Important Note on iOS Swipe

You mentioned: *"I used MaterialPageRoute and its working ie swipe worked"*

*   **If you are testing on Android:** The swipe works because Android system gestures trigger the `PopScope` logic we just wrote.
*   **If you are testing on iOS:** The native "Edge Swipe" is usually bound to the **Host App's** route (the one that pushed `PackageNavigationWrapper`).
    *   **Risk:** On iOS, swiping might still skip the internal listing and go straight to Home, because the iOS gesture detector is attached to the Host's `MaterialPageRoute`, not your inner `Navigator`.
    *   **Fix:** If you find iOS swipe skips to home, you cannot fix it purely with `PopScope`. You would need to ensure the inner `Navigator` uses `CupertinoPageRoute` **AND** often nested navigators simply don't support iOS edge swipe perfectly without using a routing package like `go_router`.

**Recommendation:**
Keep the code above. It solves the **Android** behavior perfectly (Button + Swipe). If iOS swipe behaves oddly, it is a known limitation of nested `Navigator` widgets, but the Android experience will be natural.

### Summary
*   **Where to put `PopScope`?** Around the widget that contains the nested `Navigator` (the entry point pushed from Host).
*   **Where to put `GlobalKey`?** On the nested `Navigator` widget.
*   **Route Type?** Keep `MaterialPageRoute` inside the package if it works for you, but know that `PopScope` is what makes the Back Button logic correct.