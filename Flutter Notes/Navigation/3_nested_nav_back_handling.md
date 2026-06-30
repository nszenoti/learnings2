
`PopScope` is **only** for Android back routing. iOS swipe is entirely handled by the detectors based on `canPop` value — no callback needed.

That's the complete mental model.

---

Here is the concise note summarizing the behavior of `PopScope(canPop: false)` at the Wrapper level in a Nested Navigator setup.

### 📝 Nested Navigator Back Handling Note

**Setup:**
*   **Host App** pushes **Package Wrapper**.
*   **Package Wrapper** contains **Inner Navigator**.
*   **Wrapper** has `PopScope(canPop: false)`.

| Action | Screen State | Behavior | `onPopInvoked` Called? | Result |
| :--- | :--- | :--- | :--- | :--- |
| **Android Back** | **Inner Deep** (e.g., Details) | Intercepted by Wrapper | ✅ **Yes** | You must manually pop Inner Nav in callback. |
| **Android Back** | **Inner Root** (e.g., Listing) | Intercepted by Wrapper | ✅ **Yes** | You must manually pop Outer Nav in callback. |
| **iOS Swipe** | **Inner Deep** (e.g., Details) | Handled by Inner Nav | ❌ **No** | ✅ **Works** (Inner Route `canPop` is true). |
| **iOS Swipe** | **Inner Root** (e.g., Listing) | Blocked by Inner & Outer | ❌ **No** | ❌ **Fails** (Inner says no, Outer `canPop` is false). |

### 🔍 Key Takeaways

1.  **Android Back Button:**
    *   `PopScope(canPop: false)` **does intercept** this.
    *   `onPopInvoked` **is called**.
    *   **Verdict:** You can handle this gracefully with manual logic in the callback.

2.  **iOS Swipe Gesture:**
    *   The gesture detector checks `route.canPop` **before** starting the animation.
    *   If `canPop` is `false`, the swipe is **disabled silently**.
    *   `onPopInvoked` is **NOT called** for swipe gestures if `canPop` is false.
    *   **Verdict:** Static `canPop: false` **breaks iOS Swipe** on the Inner Root screen.

3.  **The "Dead Zone":**
    *   When you are on the **Listing Screen** (Inner Root):
        *   Inner Navigator says: "I can't pop" (Swipe does nothing).
        *   Outer Navigator says: "I can't pop" (`canPop: false` disables swipe).
        *   **Result:** User is stuck unless you provide a manual Back Button.

### ✅ Best Practice Recommendation

If you must keep Nested Navigators:
1.  **Keep `PopScope(canPop: false)` on Wrapper:** This ensures Android Back Button works correctly.
2.  **Add Manual Back Button:** Place a visible back button in the **Listing Screen's AppBar** that calls `Navigator.of(context, rootNavigator: true).pop()`. This saves iOS users when swipe fails.
3.  **Ideal Fix:** If possible, refactor to a **Single Navigator** (push package screens directly to Host) to avoid this complexity entirely.
4. 