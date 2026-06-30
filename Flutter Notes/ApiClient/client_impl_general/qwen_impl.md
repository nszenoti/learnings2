
Smartbot Proj Ref

https://chat.qwen.ai/c/b6c1e546-2f45-4beb-8bb3-72408e406bbb

Here's a clean, extensible design for your Flutter API client that abstracts the underlying HTTP implementation (e.g., Dio, http) and provides unified behavior:

---

### 1. **Core Contract (`api_client.dart`)**
```dart
// lib/core/network/api_client.dart

import 'api_response.dart';

abstract class ApiClient {
  Future<ApiResponse> get(String path, {Map<String, dynamic>? query, Map<String, String>? headers});
  Future<ApiResponse> post(String path, {Object? body, Map<String, String>? headers});
  Future<ApiResponse> put(String path, {Object? body, Map<String, String>? headers});
  Future<ApiResponse> delete(String path, {Map<String, String>? headers});
}
```

---

### 2. **Unified Response (`api_response.dart`)**
```dart
// lib/core/network/api_response.dart

class ApiResponse {
  final int statusCode;
  final dynamic data;
  final String? errorMessage;

  ApiResponse.success(this.statusCode, this.data) : errorMessage = null;
  ApiResponse.error(this.statusCode, this.errorMessage) : data = null;

  bool get isSuccess => errorMessage == null;
}
```

---

### 3. **Dio Implementation (`dio_api_client.dart`)**
```dart
// lib/infrastructure/network/dio_api_client.dart

import 'package:dio/dio.dart';
import '../../core/network/api_client.dart';
import '../../core/network/api_response.dart';

class DioApiClient implements ApiClient {
  final Dio _dio;

  DioApiClient() : _dio = Dio() {
    _dio.interceptors.add(AuthInterceptor());
  }

  @override
  Future<ApiResponse> get(String path, {Map<String, dynamic>? query, Map<String, String>? headers}) async {
    try {
      final response = await _dio.get(
        path,
        queryParameters: query,
        options: Options(headers: headers),
      );
      return ApiResponse.success(response.statusCode!, response.data);
    } catch (e) {
      return _handleError(e);
    }
  }

  @override
  Future<ApiResponse> post(String path, {Object? body, Map<String, String>? headers}) async {
    try {
      final response = await _dio.post(
        path,
        data: body,
        options: Options(headers: headers),
      );
      return ApiResponse.success(response.statusCode!, response.data);
    } catch (e) {
      return _handleError(e);
    }
  }

  // ... similarly implement put/delete

  ApiResponse _handleError(Object e) {
    if (e is DioException) {
      return ApiResponse.error(
        e.response?.statusCode ?? 0,
        e.message ?? 'Unknown error',
      );
    }
    return ApiResponse.error(0, e.toString());
  }
}
```

---

### 4. **Auth Interceptor (`auth_interceptor.dart`)**
```dart
// lib/infrastructure/network/auth_interceptor.dart

import 'package:dio/dio.dart';

const String kSkipAuthParam = 'skipAuth';

class AuthInterceptor extends Interceptor {
  static const String kAuthToken = 'YOUR_AUTH_TOKEN'; // Replace with token source

  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    // Remove skipAuth from query params if present
    if (options.queryParameters.remove(kSkipAuthParam) == true) {
      // Skip auth - proceed without token
      return handler.next(options);
    }

    // Add auth token if missing in headers
    options.headers.putIfAbsent('Authorization', () => 'Bearer $kAuthToken');
    
    return handler.next(options);
  }
}
```

---

### Key Features:
1. **Abstraction**: `ApiClient` contract hides Dio/http details.
2. **Auth Handling**:
   - `skipAuth=true` in query params → removes param + skips auth.
   - Missing `Authorization` header → auto-injected via interceptor.
3. **Unified Responses**: All methods return `ApiResponse`.
4. **Extensible**: Add new methods (e.g., `patch`) to the contract without breaking existing code.

---

### Usage Example:
```dart
final apiClient = DioApiClient();

// Skips auth
final publicData = await apiClient.get('/public', query: {'skipAuth': true});

// Uses auth token
final userData = await apiClient.get('/user/profile');

// Custom headers (auth still added if missing)
final customReq = await apiClient.post(
  '/data',
  body: {'key': 'value'},
  headers: {'Custom-Header': '123'},
);
```

> **Note**: Replace `kAuthToken` with your actual token source (e.g., from `SharedPreferences` or a state management solution).

This structure lets you swap Dio for `http` later by implementing `ApiClient` with a new class, while keeping the rest of your app unchanged.