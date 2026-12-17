# Changelog

All notable changes to `jwt` will be documented in this file.

## [0.1.0] - 2026-12-17

### Added
- Initial release of `jwt` (pure Pace, zero native dependencies, Pace 0.2.0 compatible).
- `JwtClaims` builder and typed claim accessors (`sub`, `iss`, `aud`, `exp`, `nbf`, `iat`, `jti`, plus arbitrary custom claims and `getFloat`).
- `JwtVerifyOptions` for `leewaySeconds`, `expectedIss`, `expectedAud`, `expectedSub`, `validateExp`, `validateNbf`, and deterministic `nowSeconds`.
- `JwtToken` with `isExpired(nowSeconds?, leewaySeconds?)` and `expiresIn(nowSeconds?)`.
- `JwtStringExt` extension on `string` (`decodeJwtUnverified()`, `verifyJwt()`, `verifyJwtBytes()`).
- `sign`, `signBytes`, `verify`, `verifyBytes`, and `decodeUnverified` using `HS256` (`std.crypto.hmacSha256` + constant-time `hmacSha256Verify`) and Base64URL (`std.encoding`).
