
https://www.kimi.com/chat/19b6e073-1fd2-85c5-8000-09fe002fc6ad
# Understanding the `infra` Folder: A Mental Model

Think of your Flutter project as a **company office building**:

-  **`src/features`**  : Individual departments (Sales, Marketing, HR) - they do the actual business work
-  **`core`**  : Building utilities that *every* department needs (electricity, water, HVAC)
-  **`shared`**  : Shared office resources (conference rooms, kitchen, printers)
-  **`infra`**  : The building's **external connections** (internet provider, postal service, water mains, power grid)

---

## The Core Distinction

### `core/services` vs `infra/`

**`core/services`** are **app-level utilities** that stand on their own:
- Local storage service
- Logging service
- App configuration
- Navigation service
- Connectivity checker

They're **internal machinery** - your app owns them completely.

**`infra/`** (infrastructure) is your **border control** - it handles **talking to the outside world**:
- API clients (HTTP, WebSocket)
- Third-party SDKs (Firebase, Stripe, Mixpanel)
- Push notification handlers
- Analytics trackers
- Crash reporting services

**Rule of thumb**: If you need an API key, it's probably `infra`. If you could unit-test it in isolation without mocking the universe, it's probably `core`.

---

## Why Separate `infra`?

1. **Portability**: Want to swap Firebase for Supabase? Change *only* `infra/`, not your entire `core/`
2. **Testability**: You can mock `infra` at the **border** - your features don't care if it's a real API or fake data
3. **Safety**: External failures (network, auth) are contained in `infra`, can't crash your app logic
4. **Clarity**: When you see `infra`, you immediately think "here be dragons and API keys"

---

## Recommended Structure

```
lib/
├── src/                    # Feature-based modules
│   ├── auth/
│   ├── dashboard/
│   └── profile/
├── core/                   # App-wide, self-contained
│   ├── services/           # Navigation, Storage, Logging
│   ├── utils/              # Formatters, validators
│   └── constants/
├── shared/                 # Cross-feature UI/components
│   ├── widgets/
│   ├── theme/
│   └── extensions/
└── infra/                  # External world abstraction
    ├── api/                # HTTP client, interceptors
    ├── third_party/        # Firebase, Analytics
    └── repositories/       # Implementation of data sources
```

**Key intuition**: `infra` is the **translation layer** between the messy outside world and your clean app architecture.