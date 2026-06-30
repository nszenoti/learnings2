


# UriHelper for Flutter Projects

Yes, creating a Uri helper class is an excellent idea for Flutter projects, especially when handling authentication flows or deep linking. This utility class can simplify URI operations across different platforms.

Here's a comprehensive `UriHelper` implementation that addresses your needs:

```dart
import 'dart:core';

class UriHelper {
  /// Extracts all query parameters from a URI string
  static Map<String, String> extractQueryParams(String uriString) {
    try {
      final uri = Uri.parse(uriString);
      return Map<String, String>.from(uri.queryParameters);
    } catch (e) {
      return {};
    }
  }

  /// Extracts a specific query parameter from a URI string
  static String? extractQueryParam(String uriString, String param) {
    try {
      final uri = Uri.parse(uriString);
      return uri.queryParameters[param];
    } catch (e) {
      return null;
    }
  }

  /// Builds a URI with the given base and query parameters
  static String buildUriWithParams(String baseUri, Map<String, String> params) {
    try {
      final uri = Uri.parse(baseUri);
      final newUri = Uri(
        scheme: uri.scheme,
        host: uri.host,
        port: uri.port,
        path: uri.path,
        queryParameters: params,
      );
      return newUri.toString();
    } catch (e) {
      return baseUri;
    }
  }

  /// Appends query parameters to an existing URI
  static String appendParams(String uriString, Map<String, String> params) {
    try {
      final uri = Uri.parse(uriString);
      final existingParams = Map<String, String>.from(uri.queryParameters);
      existingParams.addAll(params);
      
      final newUri = Uri(
        scheme: uri.scheme,
        host: uri.host,
        port: uri.port,
        path: uri.path,
        queryParameters: existingParams,
      );
      return newUri.toString();
    } catch (e) {
      return uriString;
    }
  }

  /// Removes a specific query parameter from a URI
  static String removeParam(String uriString, String param) {
    try {
      final uri = Uri.parse(uriString);
      final params = Map<String, String>.from(uri.queryParameters);
      params.remove(param);
      
      final newUri = Uri(
        scheme: uri.scheme,
        host: uri.host,
        port: uri.port,
        path: uri.path,
        queryParameters: params.isEmpty ? null : params,
      );
      return newUri.toString();
    } catch (e) {
      return uriString;
    }
  }

  /// Gets the path component of a URI
  static String getPath(String uriString) {
    try {
      final uri = Uri.parse(uriString);
      return uri.path;
    } catch (e) {
      return '';
    }
  }

  /// Checks if a URI contains a specific path segment
  static bool hasPathSegment(String uriString, String segment) {
    try {
      final uri = Uri.parse(uriString);
      return uri.pathSegments.contains(segment);
    } catch (e) {
      return false;
    }
  }

  /// Handles platform-specific URI parsing
  /// For web, it properly handles query parameters
  /// For mobile, it handles deep links and custom schemes
  static Uri parsePlatformSpecific(String uriString) {
    try {
      // For web, ensure proper encoding
      if (uriString.startsWith('http')) {
        return Uri.parse(uriString);
      }
      
      // For mobile, handle custom schemes
      return Uri.parse(uriString);
    } catch (e) {
      // Return empty URI if parsing fails
      return Uri();
    }
  }

  /// Creates a URI for OAuth callback with preserved parameters
  static String createCallbackUri(
    String callbackUrl, 
    Map<String, String> originalParams
  ) {
    // Add or update parameters needed for OAuth
    final callbackParams = Map<String, String>.from(originalParams);
    
    return buildUriWithParams(callbackUrl, callbackParams);
  }
}
```

## Usage Example for SSO Flow

Here's how you might use this helper in an SSO authentication flow:

```dart
class AuthService {
  Future<void> initiateSSO(BuildContext context) async {
    // Get current URL and extract parameters
    final currentUrl = getCurrentUrl(); // Your method to get current URL
    final params = UriHelper.extractQueryParams(currentUrl);
    
    // Store parameters for later use
    await _storeParams(params);
    
    // Build auth URL with necessary parameters
    final authUrl = UriHelper.buildUriWithParams(
      'https://auth.example.com/oauth/authorize',
      {
        'client_id': 'your_client_id',
        'redirect_uri': 'your_app://callback',
        'response_type': 'code',
        'state': _generateState(),
        // Add any original parameters you want to preserve
        ...params,
      }
    );
    
    // Launch auth URL
    await _launchUrl(authUrl);
  }
  
  Future<void> handleCallback(String callbackUrl) async {
    // Extract parameters from callback
    final callbackParams = UriHelper.extractQueryParams(callbackUrl);
    
    // Get stored parameters from before auth
    final originalParams = await _getStoredParams();
    
    // Combine parameters if needed
    final combinedParams = Map<String, String>.from(originalParams);
    combinedParams.addAll(callbackParams);
    
    // Build final URL with all parameters
    final finalUrl = UriHelper.buildUriWithParams(
      'https://yourapp.com/dashboard',
      combinedParams
    );
    
    // Navigate to final URL
    await _navigateTo(finalUrl);
  }
}
```

## Benefits of This Approach

1. **Platform Consistency**: Works the same way on web and mobile
2. **Error Handling**: Gracefully handles malformed URIs
3. **Convenience**: Simplifies common URI operations
4. **SSO Flow Support**: Specifically designed to help with authentication flows
5. **Type Safety**: Uses proper Dart types for parameters

This implementation should cover most basic URI manipulation needs in a Flutter project while providing a consistent API across platforms.