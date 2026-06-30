
### What the tree looks like

text

Copy

```
MaterialApp
└── Overlay (yours, from builder)
    └── OverlayEntry
        └── Navigator
            └── Overlay (Navigator's, auto-created)
                └── routes / dialogs / snackbars
```

So `Overlay.of(context)` resolves to:

- **inside the builder context** → your outer overlay ✅
- **inside any screen / route** → the Navigator's overlay ✅ (normal behavior preserved)

Both calls succeed. But they're hitting different Overlay instances.