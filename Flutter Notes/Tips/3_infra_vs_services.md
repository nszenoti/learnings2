
Exactly ✅

- **Infra** → technical implementations, low-level details:
    - API clients (`HttpClient`, `OidcConfigApi`)
    - Storage / DB wrappers (real or stub)
    - External SDKs / network layer
        
- **Services** → higher-level app operations, orchestrating infra for a purpose:
    - Feature-specific logic (AuthService, AppBootstrapService)
    - Combines multiple infra classes if needed
    - Knows _what to do_, not low-level _how_

**Rule of thumb:** infra = _how_, service = _what_.

---

One-line rule:
**If a service depends on platform / web / SDK / JS / storage details → infra.**  
**If it’s pure app orchestration with no platform knowledge → core/services.**