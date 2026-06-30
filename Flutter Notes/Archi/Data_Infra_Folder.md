
```
data/
 ├── models/              # DTOs (API / DB shapes)
 │    └── user_dto.dart
 │
 ├── datasources/         # Raw data fetching
 │    ├── remote/
 │    │    └── user_api_client.dart
 │    └── local/
 │         └── user_local_ds.dart
 │
 ├── repositories/        # Repo IMPLEMENTATIONS
 │    └── user_repo_impl.dart
 │
 └── mappers/             # DTO ↔ Entity (optional but clean)
      └── user_mapper.dart
```

```
domain/
 ├── entities/
 │    └── user.dart
 ├── repositories/
 │    └── user_repository.dart   # ABSTRACT
 └── usecases/
```

```
UI → UseCase → Domain Repo (abstract)
                 ↓
          Data Repo Impl
                 ↓
          API Client / DB
```