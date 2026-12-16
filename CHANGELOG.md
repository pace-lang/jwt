# Changelog

All notable changes to `jwt` will be documented in this file.

## [0.1.0] - 2026-12-15

### Added
- Initial release of `jwt` (pure Pace, zero native dependencies).
- `JwtClaims` builder and typed claim accessors (`sub`, `iss`, `aud`, `exp`, `nbf`, `iat`, `jti`, plus arbitrary custom claims).
- `JwtVerifyOptions` for `leewaySeconds`, `expectedIss`, `expectedAud`, `expectedSub`, `validateExp`, `validateNbf`, and deterministic `nowSeconds`.
- `sign`, `signBytes`, `verify`, `verifyBytes`, and `decodeUnverified` using `HS256` (`std.crypto.hmacSha256` + constant-time `hmacSha256Verify`) and Base64URL (`std.encoding`).
