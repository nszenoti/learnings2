
**Core concept fix**: `core` holds **cross-cutting, domain-agnostic** abstractions only.

**AuthService** (feature-specific) → **Interface in `features/auth/domain/services/`, impl in `infrastructure`**.

**Golden rule**: Implementations *always* go in infra. Interfaces go in whoever *owns* the domain concept (`core` for generic stuff like Storage, `features/X` for auth).

```dart
// Correct
core/services/           # Only generic: Logging, Storage, etc.
features/auth/domain/    # Feature-specific abstractions
infrastructure/          # ALL concrete code
```

Stop using `core/services` as a dumping ground for feature logic.