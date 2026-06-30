
### 🧭 Recommendation

**Avoid `initialize()` inside `AuthService` unless absolutely forced.**  
Prefer **creating + registering the service only when config is ready** — even if that happens in a screen.

It’s cleaner, safer, and scales better. The "two-phase init" pattern is a **necessary evil**, not a best practice.