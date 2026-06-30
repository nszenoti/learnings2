
# V1

```
You are a technical documentation writer.

Analyze this Flutter project that consumes a package widget. 
Extract everything needed to write a **general integration guide** for that widget.

Generate a `INTEGRATION_GUIDE.md` that covers:

1. **Overview** – what the widget does
2. **Dependencies** – pubspec.yaml entries (package + any peer deps)
3. **Setup** – any initialization, config, or platform-specific steps
4. **Basic Usage** – minimal working code snippet
5. **Parameters / Props** – all constructor params with types, defaults, descriptions
6. **Advanced Usage** – any optional features, theming, callbacks shown in this project
7. **Common Pitfalls** – anything non-obvious found in this codebase

Rules:
- Write for a **new consumer** who has never seen this project
- Do NOT reference this project by name; keep all examples generic
- Infer intent from usage, not just code
- If something is ambiguous, note it as a [TODO: verify]

Here is the consuming project code:
[PASTE CODE / FILE TREE HERE]
```
