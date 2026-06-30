
You are absolutely correct. I stand corrected on that specific behavior.

**The Problem:**
On iOS, the swipe gesture is bound to the `PageRoute`. Since your Package has an **Inner Navigator**, the Inner `MaterialPageRoute` (for the Listing screen) has its own gesture detector.
1.  **Swipe on Details:** Inner Navigator pops (Works).
2.  **Swipe on Listing (Root):** Inner Navigator's gesture detector fires, sees it's the root, **consumes the gesture**, and does nothing. It **does not pass the event up** to the Outer `PopScope`.

This leaves you stuck on the Listing screen when swiping.

**The Solution:**
You must intercept the pop request **inside the Package's Root Screen (Listing)** and manually delegate it to the Host (Outer) Navigator.

Here is the robust setup to handle both Android Back and iOS Swipe correctly.

### 1. The Package Entry Wrapper (Host App Side)
Keep the `PopScope` here primarily for the **Android Back Button**.

```dart
class PackageEntryWrapper extends StatelessWidget {
  // Key to check inner stack status
  final GlobalKey<NavigatorState> _innerNavKey = GlobalKey<NavigatorState>();

  @override
  Widget build(BuildContext context) {
    return PopScope(
      // Intercept Android Back Button
      canPop: false, 
      onPopInvoked: (didPop) {
        if (didPop) return;
        
        // If Inner Nav has pages, pop inner. 
        // If Inner Nav is empty, pop outer (Host).
        if (_innerNavKey.currentState?.canPop() == true) {
          _innerNavKey.currentState?.pop();
        } else {
          Navigator.of(context).pop();
        }
      },
      child: Scaffold(
        body: Navigator(
          key: _innerNavKey,
          initialRoute: '/listing',
          onGenerateRoute: (settings) {
            // ROUTE CONFIGURATION BELOW
            return _buildRoute(settings);
          },
        ),
      ),
    );
  }

  Route _buildRoute(RouteSettings settings) {
    // 2. THE FIX: Wrap the ROOT screen (Listing) specifically
    if (settings.name == '/listing') {
      return MaterialPageRoute(
        settings: settings,
        builder: (_) => PopScope(
          canPop: false, // Intercept pop request
          onPopInvoked: (didPop) {
            if (didPop) return;
            // DELEGATE TO HOST (ROOT) NAVIGATOR
            // This fixes the iOS Swipe on Root Screen issue
            Navigator.of(_, rootNavigator: true).pop(); 
          },
          child: ListingScreen(),
        ),
      );
    }

    // Normal routes (Details, etc.)
    return MaterialPageRoute(
      settings: settings,
      builder: (_) => DetailsScreen(),
    );
  }
}
```

### Why this works

1.  **Android Back Button:**
    *   Pressing Back triggers the **Wrapper's** `PopScope`.
    *   Logic checks: Is Inner Nav empty? Yes. -> Pops Host. (Works).
2.  **iOS Swipe on Details:**
    *   Inner Navigator handles it naturally. (Works).
3.  **iOS Swipe on Listing (Root):**
    *   Inner Navigator's gesture detector fires.
    *   It sees the `ListingScreen` is wrapped in a `PopScope`.
    *   `PopScope` intercepts the request (because `canPop: false`).
    *   `onPopInvoked` runs `Navigator.of(_, rootNavigator: true).pop()`.
    *   This explicitly tells the **Host App's Navigator** to pop the `PackageEntryWrapper`.
    *   **Result:** Swipe works on the root screen too.

### Key Takeaway
*   **`PopScope` on Wrapper:** Handles Android Back Button logic safely.
*   **`PopScope` on Inner Root Screen:** Handles iOS Swipe propagation when the inner stack is empty.
*   **`rootNavigator: true`:** This is the magic flag. It ensures that when the Package says "Pop", it skips the Inner Navigator and pops the Host App's route instead.

### Note on `rootNavigator: true`
Ensure your Host App's Navigator is indeed the root. If your Host App *also* has nested navigators (e.g., BottomNavigationBar with separate navigators per tab), `rootNavigator: true` might pop the whole app.
*   **If Host uses BottomNav:** Use `Navigator.of(context).pop()` from the Wrapper, but for the Inner Root Screen, you might need to pass the Host's `NavigatorState` key down to the package to pop the specific tab's navigator.
*   **If Host is Standard:** `rootNavigator: true` is perfect.