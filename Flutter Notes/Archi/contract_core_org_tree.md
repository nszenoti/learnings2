https://chat.z.ai/c/85cfd207-c7f5-4469-9f22-ea2c9344e9f1

```
lib/
├── core/
│   ├── constants/
│   ├── errors/
│   ├── utils/
│   └── contracts/
│       ├── services/
│       │   ├── api_service.dart
│       │   ├── storage_service.dart
│       │   └── notification_service.dart
│       └── repositories/
│           ├── auth_repository.dart
│           └── user_repository.dart
├── data/
│   ├── datasources/
│   │   ├── api/
│   │   │   └── api_service_impl.dart
│   │   └── storage/
│   │       └── storage_service_impl.dart
│   ├── models/
│   └── repositories/
│       ├── auth_repository_impl.dart
│       └── user_repository_impl.dart
└── domain/
    ├── entities/
    ├── usecases/
    └── ...
```