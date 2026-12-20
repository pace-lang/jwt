# Changelog

All notable changes to `jwt` will be documented in this file.

## [1.0.0] - 2026-12-20

First stable release of `jwt` (pure Pace, zero native dependencies).

### Added
- RFC 7519 §4.1.3 array `aud` claim support via `JwtClaims.withAudList(audiences)` and `audList`, verified against `JwtVerifyOptions.expectedAud`.

### Fixed
- Made `JwtClaims.get()` / `getString()` / `getInt()` consistent between freshly built and decoded claims by checking registered fields first.
- Guarded `JwtClaims.withClaim()` so registered claim keys (`sub`, `iss`, `aud`, `exp`, `nbf`, `iat`, `jti`) update typed fields only when their value type matches RFC 7519.

### Changed
- Documented `HS256`-only scope, `exp` exclusive (`now - leeway >= exp`), `nbf` inclusive (`now + leeway < nbf`), and negative `leewaySeconds` clamping to `0`.

### Tests
- Added coverage for `JwtClaims.get*()` consistency, `withClaim()` registered-key type guard, array `aud` claims, `JwtClaims.fromJson()` type errors, non-UTF-8 binary secrets with `kid`, and malformed base64url/JSON segments.

## [0.2.0] - 2026-12-19

### Security
- `verifyBytes()` now checks `header.alg == "HS256"` and verifies the HMAC-SHA256 signature **before** decoding or JSON-parsing the untrusted payload, preventing forged tokens from triggering payload parsing work or leaking claim-type error messages.

### Changed
- **Performance:**
  - Pre-encoded the default `{"alg":"HS256","typ":"JWT"}` JOSE header in `signBytes()` when `kid` is `null`.
  - Avoided cloning the freshly parsed payload `JsonValue` in `decodeUnverified()` and `verifyBytes()` (kept cloning in public `JwtClaims.fromJson()`).
- Updated `[environment].sdk` to `>=0.3.0` and `repository` to `https://github.com/pace-lang/jwt` (and `example/pace.toml`).

## [0.1.0] - 2026-12-17

### Added
- Initial release of `jwt` (pure Pace, zero native dependencies, Pace 0.2.0 compatible).
- `JwtClaims` builder and typed claim accessors (`sub`, `iss`, `aud`, `exp`, `nbf`, `iat`, `jti`, plus arbitrary custom claims and `getFloat`).
- `JwtVerifyOptions` for `leewaySeconds`, `expectedIss`, `expectedAud`, `expectedSub`, `validateExp`, `validateNbf`, and deterministic `nowSeconds`.
- `JwtToken` with `isExpired(nowSeconds?, leewaySeconds?)` and `expiresIn(nowSeconds?)`.
- `JwtStringExt` extension on `string` (`decodeJwtUnverified()`, `verifyJwt()`, `verifyJwtBytes()`).
- `sign`, `signBytes`, `verify`, `verifyBytes`, and `decodeUnverified` using `HS256` (`std.crypto.hmacSha256` + constant-time `hmacSha256Verify`) and Base64URL (`std.encoding`).
