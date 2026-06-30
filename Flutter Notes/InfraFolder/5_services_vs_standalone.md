
**General pattern:**

**Top level = Technical infrastructure (HOW)**
```
infra/
├── api/          # HTTP client primitives
├── storage/      # Persistence primitives  
├── database/     # DB connection/ORM
├── cache/        # Caching layer
```

**`services/` = Feature implementations (WHAT)**
```
infra/
└── services/
    ├── auth/       # Authentication feature
    ├── payment/    # Payment feature
    ├── analytics/  # Analytics feature
    └── notification/
```

**The rule:**
- **Standalone = Technology/framework primitives** (reusable infrastructure)
- **`services/` = Business feature implementations** (domain-specific logic)

**Example:**
- `infra/api/dio_client.dart` → Generic HTTP client ✅ top level
- `infra/services/auth/oauth_service.dart` → Uses API client for auth ✅ in services

**However,** if you only have a few features, skip `services/` and put everything flat. Only group when you have 8+ folders.