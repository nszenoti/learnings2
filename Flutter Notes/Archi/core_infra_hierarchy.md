
```
lib/core/
├── constants/          # App-wide constants
│   ├── storage_keys.dart
│   └── app_constants.dart
│
├── models/            # Domain models/entities
│   ├── auth/
│   │   ├── auth_user.dart
│   │   └── auth_token.dart
│   └── api/
│       └── api_response.dart
│
├── services/          # Domain services (business logic)
│   ├── auth/
│   │   ├── token_manager.dart
│   │   └── auth_service.dart      # abstract if needed
│   ├── storage.dart               # Storage interface (moved from infra)
│   └── api_client.dart            # API client interface
│
├── exceptions/        # Domain exceptions
│   ├── auth_exception.dart
│   ├── storage_exception.dart
│   └── api_exception.dart
│
├── extensions/        # Dart extensions
│   └── storage_extension.dart
│
└── utils/            # Pure utility functions
    └── validators.dart
```

```
lib/infra/
├── storage/           # Storage implementations
│   ├── local_storage.dart         # SharedPreferences impl
│   ├── secure_storage.dart        # FlutterSecureStorage impl
│   └── memory_storage.dart        # In-memory for testing
│
├── api/              # HTTP client implementations
│   ├── dio_client.dart            # Dio implementation
│   ├── http_client.dart           # dart:http implementation
│   └── interceptors/
│       ├── auth_interceptor.dart
│       ├── logging_interceptor.dart
│       └── error_interceptor.dart
│
├── services/         # Service implementations
│   ├── auth/
│   │   ├── oauth_service_impl.dart
│   │   └── biometric_auth_impl.dart
│   ├── analytics/
│   │   └── firebase_analytics_impl.dart
│   └── notification/
│       └── fcm_service_impl.dart
│
├── repositories/     # Data access implementations
│   ├── user_repository_impl.dart
│   └── settings_repository_impl.dart
│
└── platform/        # Platform-specific code
    ├── web/
    │   └── js_bridge.dart
    └── mobile/
        └── native_bridge.dart
```