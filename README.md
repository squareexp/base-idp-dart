# Base IdP Dart SDK

The official Dart SDK for integrating with Square Experience Cloud's Base Identity Provider.

## Overview

This package provides a secure and easy way to interact with the Square Experience Base IdP in your Dart and Flutter applications. It handles:

- OAuth 2.0 Authorization Code flow with PKCE
- Token exchange and rotation
- Local PASETO v4.public token validation (using Ed25519)
- Fetching and caching IdP public keys

## Features

- **Secure by Default:** Utilizes PASETO instead of JWT for strict cryptographic safety.
- **Cross-Platform:** Works seamlessly in pure Dart servers, CLIs, and Flutter apps (iOS, Android, Web, macOS, Windows, Linux).
- **Auto-Refresh:** Automatically handles token rotation before expiration.

## Getting Started

Add `base_idp_dart` to your `pubspec.yaml`:

```yaml
dependencies:
  base_idp_dart: ^1.0.0
```

## Usage

```dart
import 'package:base_idp_dart/base_idp_dart.dart';

void main() async {
  final authClient = BaseIdpClient(
    issuer: 'https://authlayer.squareexp.com',
    clientId: 'your-client-id',
    redirectUri: 'your-app://callback',
    scopes: ['openid', 'profile', 'myproduct:read'],
  );

  // Example: Validating a PASETO token locally
  final isValid = await authClient.verifyToken(pasetoToken);
  print('Token is valid: $isValid');
}
```

## Additional Information

For complete documentation on the Base IdP architecture and API surface, refer to the Square Experience Cloud developer docs. To report bugs or request features, please open an issue in this repository.
