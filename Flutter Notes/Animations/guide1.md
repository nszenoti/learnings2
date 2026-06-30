
Here's a concise breakdown of Flutter animations — what exists and the key decision you need to make most often.

**The mental model: implicit vs explicit**

The single most important decision in Flutter animation is whether you need to *control* the animation yourself or just *declare* what you want.---

## The two camps

**Implicit animations** (the `Animated*` family) are the "set it and forget it" option. You just change a value and Flutter smoothly transitions to the new state. Under the hood, Flutter handles the controller, the ticker, everything. You never touch `AnimationController`. The trade-off is that you have little control over *when* it plays, *how* it chains, or *exactly* what it does.

```dart
// Change color or size — Flutter animates the diff automatically
AnimatedContainer(
  duration: Duration(milliseconds: 300),
  width: _expanded ? 200 : 100,
  color: _expanded ? Colors.blue : Colors.red,
)
```

**Explicit animations** give you an `AnimationController` — a clock you own. You `forward()`, `reverse()`, `repeat()`, listen to its value, and compose it with `Tween` and `CurvedAnimation`. It's more code, but you get full control: sequencing, reversals, physics, looping only N times, etc.

```dart
// You own the clock
_controller = AnimationController(vsync: this, duration: Duration(seconds: 1));
_anim = Tween<double>(begin: 0, end: 1).animate(
  CurvedAnimation(parent: _controller, curve: Curves.easeOut),
);
// Trigger whenever you want
_controller.forward();
```

---

## The practical rule of thumb

Use **implicit** (`AnimatedContainer`, `AnimatedOpacity`, `AnimatedSwitcher`, etc.) whenever the animation is a reaction to a state change — something toggling, expanding, fading in or out. This covers ~80% of day-to-day UI animation.

Switch to **explicit** (`AnimationController` + `AnimatedBuilder`) when you need any of these: play/pause/reverse control, chaining multiple animations in sequence, repeating forever, physics-based motion, or driving an animation from a gesture's progress.

---

## Key concepts you'll use constantly

`Tween` defines the range — it maps the controller's 0→1 progress to any values you want (double, color, offset, size).

`CurvedAnimation` wraps the controller and applies an easing curve (`Curves.easeInOut`, `Curves.bounceOut`, etc.) so the motion feels natural.

`AnimatedBuilder` is the workhorse widget for explicit animations — it rebuilds its subtree whenever the controller ticks.

`vsync: this` (with `SingleTickerProviderStateMixin`) prevents the animation from consuming CPU when the widget isn't visible. Always add this to the `State` class that owns the controller.

`Hero` is a special category — it automatically animates a shared widget across route transitions. You just tag the same widget with the same `tag` on both screens.

---

The moment most Flutter beginners level up is when they internalize: *start with implicit, reach for a controller only when implicit can't do what you need.*