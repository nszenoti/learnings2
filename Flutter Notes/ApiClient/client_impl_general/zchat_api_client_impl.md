


Of course. This is a classic and excellent use case for Clean Architecture principles. Here's a simple, subtle, and extensible implementation.

### 1. Core Layer: The Contract and Unified Response

This layer defines *what* the API client can do, without caring *how* it's done.

#### `core/models/api_response.dart`
A unified response model ensures the rest of your app always handles responses in the same way.

```dart
// lib/core/models/api_response.dart

/// A unified response wrapper for all API calls.
class ApiResponse<T> {
  final T? data;
  final String? error;
  final int? statusCode;

  ApiResponse({this.data, this.error, this.statusCode});

  bool get isSuccess => error == null && data != null;
}
```

#### `core/contracts/services/api_client_contract.dart`
The abstract contract that defines the essential HTTP methods.

```dart
// lib/core/contracts/services/api_client_contract.dart

import 'package:my_app/core/models/api_response.dart';

abstract class ApiClientContract {
  Future<ApiResponse> get<T>(
    String path, {
    Map<String, dynamic>? queryParameters,
    Map<String, dynamic>? headers,
  });

  Future<ApiResponse> post<T>(
    String path, {
    dynamic data,
    Map<String, dynamic>? queryParameters,
    Map<String, dynamic>? headers,
  });

  Future<ApiResponse> put<T>(
    String path, {
    dynamic data,
    Map<String, dynamic>? queryParameters,
    Map<String, dynamic>? headers,
  });

  Future<ApiResponse> delete<T>(
    String path, {
    Map<String, dynamic>? queryParameters,
    Map<String, dynamic>? headers,
  });
}
```

---

### 2. Infrastructure Layer: The Dio Implementation

This layer contains the concrete implementation using Dio and the custom interceptor logic.

#### `infra/dio/interceptors/auth_interceptor.dart`
This is the heart of your advanced requirements. It checks for the `skipAuth` flag and adds the token when needed.

```dart
// lib/infra/dio/interceptors/auth_interceptor.dart

import 'package:dio/dio.dart';

/// A placeholder for your token management service.
/// This would likely get the token from secure storage.
abstract class TokenService {
  Future<String?> getAccessToken();
}

class AuthInterceptor extends Interceptor {
  final TokenService _tokenService;

  AuthInterceptor(this._tokenService);

  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    // 1. Check for the skipAuth flag in query parameters
    final skipAuth = options.queryParameters['skipAuth'] == true;
    
    if (skipAuth) {
      // If skipping, remove the query param so it's not sent to the server
      options.queryParameters.remove('skipAuth');
      // Continue with the request without adding auth
      handler.next(options);
      return;
    }

    // 2. If not skipping, check if an Authorization header is already present
    if (options.headers['Authorization'] != null) {
      // Header already exists, so we don't need to add it.
      handler.next(options);
      return;
    }

    // 3. If no header, try to add the token
    _addAuthToken(options).then((_) {
      // Continue with the request after attempting to add the token
      handler.next(options);
    }).catchError((error) {
      // If getting the token fails, you can handle it here.
      // For now, we'll just proceed without it.
      handler.next(options);
    });
  }

  Future<void> _addAuthToken(RequestOptions options) async {
    final token = await _tokenService.getAccessToken();
    if (token != null) {
      options.headers['Authorization'] = 'Bearer $token';
    }
  }
}
```

#### `infra/dio/dio_api_client.dart`
The concrete implementation of the `ApiClientContract`.

```dart
// lib/infra/dio/dio_api_client.dart

import 'package:dio/dio.dart';
import 'package:my_app/core/contracts/services/api_client_contract.dart';
import 'package:my_app/core/models/api_response.dart';

class DioApiClient implements ApiClientContract {
  final Dio _dio;

  DioApiClient(this._dio);

  @override
  Future<ApiResponse> get<T>(
    String path, {
    Map<String, dynamic>? queryParameters,
    Map<String, dynamic>? headers,
  }) async {
    try {
      final response = await _dio.get<T>(
        path,
        queryParameters: queryParameters,
        options: Options(headers: headers),
      );
      return ApiResponse(data: response.data, statusCode: response.statusCode);
    } on DioException catch (e) {
      return _handleDioError(e);
    }
  }

  @override
  Future<ApiResponse> post<T>(
    String path, {
    dynamic data,
    Map<String, dynamic>? queryParameters,
    Map<String, dynamic>? headers,
  }) async {
    try {
      final response = await _dio.post<T>(
        path,
        data: data,
        queryParameters: queryParameters,
        options: Options(headers: headers),
      );
      return ApiResponse(data: response.data, statusCode: response.statusCode);
    } on DioException catch (e) {
      return _handleDioError(e);
    }
  }

  @override
  Future<ApiResponse> put<T>(
    String path, {
    dynamic data,
    Map<String, dynamic>? queryParameters,
    Map<String, dynamic>? headers,
  }) async {
    try {
      final response = await _dio.put<T>(
        path,
        data: data,
        queryParameters: queryParameters,
        options: Options(headers: headers),
      );
      return ApiResponse(data: response.data, statusCode: response.statusCode);
    } on DioException catch (e) {
      return _handleDioError(e);
    }
  }

  @override
  Future<ApiResponse> delete<T>(
    String path, {
    Map<String, dynamic>? queryParameters,
    Map<String, dynamic>? headers,
  }) async {
    try {
      final response = await _dio.delete<T>(
        path,
        queryParameters: queryParameters,
        options: Options(headers: headers),
      );
      return ApiResponse(data: response.data, statusCode: response.statusCode);
    } on DioException catch (e) {
      return _handleDioError(e);
    }
  }

  ApiResponse _handleDioError(DioException e) {
    return ApiResponse(
      error: e.message ?? 'An unknown error occurred',
      statusCode: e.response?.statusCode,
    );
  }
}
```

---

### 3. Dependency Injection Setup

Using a service locator like `get_it` is the perfect way to wire this all up.

#### `lib/service_locator.dart`
```dart
import 'package:dio/dio.dart';
import 'package:get_it/get_it.dart';
import 'package:my_app/core/contracts/services/api_client_contract.dart';
import 'package:my_app/infra/dio/dio_api_client.dart';
import 'package:my_app/infra/dio/interceptors/auth_interceptor.dart';

// This is a mock implementation for demonstration
class MockTokenService implements TokenService {
  @override
  Future<String?> getAccessToken() async {
    // In a real app, you'd fetch this from secure storage
    return "my-super-secret-jwt-token";
  }
}

final sl = GetIt.instance;

Future<void> initializeDependencies() async {
  // 1. Register the TokenService
  sl.registerLazySingleton<TokenService>(() => MockTokenService());

  // 2. Configure and register Dio
  final dio = Dio(BaseOptions(baseUrl: "https://api.yourapp.com"));
  
  // 3. Add our custom AuthInterceptor
  dio.interceptors.add(AuthInterceptor(sl()));
  
  // You can add other interceptors here, like logging
  // dio.interceptors.add(LogInterceptor(responseBody: true));

  // 4. Register the ApiClientContract, providing the Dio instance
  sl.registerLazySingleton<ApiClientContract>(() => DioApiClient(dio));
}
```
Call `initializeDependencies()` before you run your app (e.g., in `main()`).

---

### How to Use It in Your App

Now, anywhere in your app (e.g., in a repository), you can use the client without knowing it's Dio.

```dart
// In some repository or service file
class UserRepository {
  // Get the client from the service locator
  final ApiClientContract _apiClient = sl<ApiClientContract>();

  Future<ApiResponse<Map<String, dynamic>>> fetchUserProfile() async {
    // This request WILL have the auth token added by the interceptor
    return _apiClient.get<Map<String, dynamic>>('/user/profile');
  }

  Future<ApiResponse> login(String email, String password) async {
    // This request will SKIP auth because of the query parameter
    return _apiClient.post(
      '/auth/login',
      data: {'email': email, 'password': 'password'},
      queryParameters: {'skipAuth': true},
    );
  }
}
```

### Benefits of this Approach

*   **Swappable Implementation**: If you want to switch from Dio to the `http` package, you only need to create a new `HttpApiClient` that implements `ApiClientContract` and change the registration in your service locator. The rest of your app remains untouched.
*   **Testability**: You can easily create a `MockApiClient` for your unit tests that returns predefined `ApiResponse` objects.
*   **Centralized Logic**: All request/response handling, including auth and error mapping, is centralized in the `DioApiClient` and its interceptors.
*   **Clean & Consistent API**: The rest of your app works with a simple, predictable `ApiResponse` object, making your business logic cleaner.