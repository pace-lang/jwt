# jwt

Pure-Pace **RFC 7519 JSON Web Token (JWT)** `HS256` signing, constant-time verification, and claims validation — zero native dependencies (`v1.0.0`).

---

## Table of Contents

1. [Overview & Design Goals](#overview--design-goals)
2. [Installation](#installation)
3. [Quickstart](#quickstart)
4. [API Reference](#api-reference)
   - [Top-Level Functions](#top-level-functions)
   - [`JwtHeader`](#jwtheader)
   - [`JwtClaims`](#jwtclaims)
   - [`JwtVerifyOptions`](#jwtverifyoptions)
   - [`JwtToken`](#jwttoken)
   - [`JwtStringExt`](#jwtstringext)
5. [Common Recipes](#common-recipes)
   - [Access Tokens with Expiration & Custom Claims](#access-tokens-with-expiration--custom-claims)
   - [Multiple Audiences (`aud` Array)](#multiple-audiences-aud-array)
   - [Binary Signing Keys & Key Rotation (`kid`)](#binary-signing-keys--key-rotation-kid)
   - [Integrating with `stride` (`bearerAuth`)](#integrating-with-stride-bearerauth)
6. [Security & RFC 7519 Semantics](#security--rfc-7519-semantics)
7. [Deterministic Testing](#deterministic-testing)
8. [Error Messages Reference](#error-messages-reference)
9. [Local Development](#local-development)

---

## Overview & Design Goals

- **Pure Pace, zero C/native dependencies:** Built on `std.crypto`, `std.encoding`, `std.json`, and `std.time`.
- **`HS256`-only by design:** Prevents `alg=none` and asymmetric/symmetric algorithm-confusion attacks.
- **Verify before parse:** `verifyBytes()` checks `header.alg == "HS256"` and verifies the HMAC-SHA256 signature in constant time *before* decoding or JSON-parsing the untrusted payload.
- **Strict, typed claims:** Registered claims (`sub`, `iss`, `aud`, `exp`, `nbf`, `iat`, `jti`) have typed fields and RFC 7519 validation.

---

## Installation

Add `jwt` to your `pace.toml`:

```bash
pace add jwt
```

---

## Quickstart

```pace
import jwt as jwt
import jwt { JwtClaims, JwtVerifyOptions, JwtStringExt }

fn main() {
    let secret = "super-secret-signing-key"

    let claims = JwtClaims()
        .withSub("user_42")
        .withIss("api.pace.dev")
        .withAudList(["api", "web"])
        .withExpiresIn(3600)
        .withClaim("role", "admin")

    let token = jwt.sign(claims, secret, "key-1")!
    let opts = JwtVerifyOptions()
        .withIssuer("api.pace.dev")
        .withAudience("web")
        .withLeeway(5)

    let verified = token.verifyJwt(secret, opts)!
    println("kid=${verified.header.kid ?? ""}")
    println("sub=${verified.claims.sub ?? ""}")
    println("role=${verified.claims.getString("role") ?? ""}")
    println("expiresIn=${verified.expiresIn() ?? 0}s")
}
```

---

## API Reference

### Top-Level Functions

Import via `import jwt as jwt`:

| Function | Signature | Description |
| --- | --- | --- |
| `sign` | `(claims: JwtClaims, secret: string, kid: string? = null) -> Result<string, string>` | Signs `claims` using UTF-8 `secret` and `HS256`. Rejects empty secrets. |
| `signBytes` | `(claims: JwtClaims, secret: Bytes, kid: string? = null) -> Result<string, string>` | Signs `claims` using raw key `Bytes` and `HS256`. Rejects empty secrets. |
| `verify` | `(token: string, secret: string, options: JwtVerifyOptions = JwtVerifyOptions()) -> Result<JwtToken, string>` | Verifies signature in constant time and validates claims against `options`. |
| `verifyBytes` | `(token: string, secret: Bytes, options: JwtVerifyOptions = JwtVerifyOptions()) -> Result<JwtToken, string>` | Same as `verify`, using raw key `Bytes`. |
| `decodeUnverified` | `(token: string) -> Result<JwtToken, string>` | Decodes header, payload, and signature **without** verifying signature or timestamps. |

> **Warning:** Never trust claims returned by `decodeUnverified()` for authentication or authorization. Use it only for inspecting unverified metadata such as `header.kid` before choosing a key for `verify()`.

---

### `JwtHeader`

Parsed JOSE header attached to `JwtToken.header`:

| Field | Type | Default | Notes |
| --- | --- | --- | --- |
| `alg` | `string` | `"HS256"` | Required string on decode; must equal `"HS256"` in `verify`/`verifyBytes`. |
| `typ` | `string` | `"JWT"` | Defaults to `"JWT"` if omitted or non-string in incoming header. |
| `kid` | `string?` | `null` | Optional key identifier set via `sign(..., kid)` or read from incoming header. |

---

### `JwtClaims`

Registered fields and custom claims object (`JwtClaims.custom: JsonValue`):

| Field | Type | RFC 7519 Claim |
| --- | --- | --- |
| `sub` | `string?` | Subject |
| `iss` | `string?` | Issuer |
| `aud` | `string?` | Single audience string (also set when `audList` has length `1`) |
| `audList` | `List<string>?` | Audience string array (RFC 7519 §4.1.3) |
| `exp` | `int?` | Expiration time (Unix epoch seconds) |
| `nbf` | `int?` | Not-before time (Unix epoch seconds) |
| `iat` | `int?` | Issued-at time (Unix epoch seconds) |
| `jti` | `string?` | JWT ID |
| `custom` | `JsonValue` | Arbitrary JSON object for custom claims |

#### Builders

- `withSub(sub: string) -> JwtClaims`
- `withIss(iss: string) -> JwtClaims`
- `withAud(aud: string) -> JwtClaims` — sets single string `aud` and clears `audList`.
- `withAudList(audiences: List<string>) -> JwtClaims` — sets `audList` (and sets `aud` if `len == 1`).
- `withExp(epochSeconds: int) -> JwtClaims`
- `withExpiresIn(seconds: int) -> JwtClaims` — sets `iat = now` and `exp = now + seconds`.
- `withNbf(epochSeconds: int) -> JwtClaims`
- `withIat(epochSeconds: int) -> JwtClaims`
- `withJti(jti: string) -> JwtClaims`
- `withClaim(key: string, val: Any) -> JwtClaims` — sets a custom claim (`string`, `int`, `float`, `bool`, `List`, `Map`, or `JsonValue`). If `key` is a registered claim name, the typed field is updated **only** when the value's type matches RFC 7519 (mismatched types are ignored so invalid registered claims cannot be emitted).

#### Accessors

Consistent across both newly built and decoded `JwtClaims` (registered fields are checked first, then `custom`):

- `get(key: string) -> JsonValue?`
- `getString(key: string) -> string?`
- `getInt(key: string) -> int?`
- `getBool(key: string) -> bool?`
- `getFloat(key: string) -> float?`

#### Serialization

- `toJson() -> JsonValue` — clones `custom` and overlays non-null registered fields.
- `JwtClaims.fromJson(v: JsonValue) -> Result<JwtClaims, string>` — parses and validates registered claim types from a JSON object (cloning `v`).

---

### `JwtVerifyOptions`

| Method | Default | Effect |
| --- | --- | --- |
| `withLeeway(seconds: int)` | `0` | Clock-skew tolerance in seconds for `exp` and `nbf`. Negative values are clamped to `0`. |
| `withIssuer(issuer: string)` | `null` | Requires `claims.iss == issuer`. |
| `withAudience(audience: string)` | `null` | Requires `claims.aud == audience` or `audience` present in `claims.audList`. |
| `withSubject(subject: string)` | `null` | Requires `claims.sub == subject`. |
| `withValidateExp(enabled: bool)` | `true` | Enables or disables `exp` expiration checking. |
| `withValidateNbf(enabled: bool)` | `true` | Enables or disables `nbf` not-before checking. |
| `withNow(epochSeconds: int)` | `null` | Overrides current Unix time for deterministic verification/tests. |

---

### `JwtToken`

Returned by `verify`, `verifyBytes`, and `decodeUnverified`:

- Fields: `header: JwtHeader`, `claims: JwtClaims`, `rawHeader: string`, `rawPayload: string`, `signature: Bytes`.
- `isExpired(nowSeconds: int? = null, leewaySeconds: int = 0) -> bool` — returns `false` if `claims.exp` is `null`, otherwise `now - leeway >= claims.exp!`.
- `expiresIn(nowSeconds: int? = null) -> int?` — returns `claims.exp! - now`, or `null` when `claims.exp` is `null`.

---

### `JwtStringExt`

Import via `import jwt { JwtStringExt }`:

- `str.decodeJwtUnverified() -> Result<JwtToken, string>`
- `str.verifyJwt(secret: string, options: JwtVerifyOptions = JwtVerifyOptions()) -> Result<JwtToken, string>`
- `str.verifyJwtBytes(secret: Bytes, options: JwtVerifyOptions = JwtVerifyOptions()) -> Result<JwtToken, string>`

---

## Common Recipes

### Access Tokens with Expiration & Custom Claims

```pace
let claims = JwtClaims()
    .withSub("usr_123")
    .withIss("https://auth.example.com")
    .withExpiresIn(900) // 15 minutes
    .withClaim("role", "editor")
    .withClaim("orgId", 7)

let token = jwt.sign(claims, secret)!
```

### Multiple Audiences (`aud` Array)

```pace
let claims = JwtClaims()
    .withSub("svc-worker")
    .withAudList(["orders-api", "billing-api"])
    .withExpiresIn(300)

let token = jwt.sign(claims, secret)!

// Succeeds if expected audience matches any entry in audList
let ok = jwt.verify(token, secret, JwtVerifyOptions().withAudience("billing-api"))!
```

### Binary Signing Keys & Key Rotation (`kid`)

Use `decodeUnverified()` only to read `header.kid`, look up the matching key from your keyring, and then call `verifyBytes()`:

```pace
fn verifyWithKeyring(token: string, keys: Map<string, Bytes>) -> Result<JwtToken, string> {
    let preview = jwt.decodeUnverified(token)?
    let kid = preview.header.kid ?? "default"
    let key = keys.get(kid)

    if key == null {
        return error("Unknown signing key: ${kid}")
    }

    return jwt.verifyBytes(token, key!)
}
```

### Integrating with `stride` (`bearerAuth`)

```pace
import jwt as jwt
import jwt { JwtVerifyOptions }
import stride

let auth = bearerAuth((token: string, _c: Context) -> Result<Any, string> => {
    let opts = JwtVerifyOptions().withIssuer("api.pace.dev").withLeeway(5)
    let verified = jwt.verify(token, secret, opts)?
    return ok(verified.claims)
})

app.use("/api/*", auth)
```

---

## Security & RFC 7519 Semantics

- **Algorithm restriction:** Only `HS256` is accepted. Tokens with `alg: "none"`, `RS256`, etc. are rejected immediately.
- **Constant-time signature check:** Uses `std.crypto.hmacSha256Verify`.
- **Signature checked before payload parsing:** Forged tokens fail with `"Invalid JWT signature"` without decoding or parsing the payload JSON.
- **Timestamp boundaries:**
  - `exp` is **exclusive**: expired when `now - leeway >= exp`.
  - `nbf` is **inclusive**: invalid when `now + leeway < nbf`.
  - Negative `leewaySeconds` is clamped to `0`.
- **Secret validation:** Empty `string` or `Bytes` secrets are rejected by both `sign*` and `verify*`. Use high-entropy random secrets (at least 32 bytes / 256 bits) in production.

---

## Deterministic Testing

Use `withNow(epochSeconds)` on `JwtVerifyOptions` and pass `nowSeconds` to `isExpired()` / `expiresIn()` so tests never depend on wall-clock timing:

```pace
let claims = JwtClaims().withSub("u1").withNbf(1000).withExp(2000)
let token = jwt.sign(claims, "test-secret")!

assertOk(jwt.verify(token, "test-secret", JwtVerifyOptions().withNow(1500)))
assertErr(jwt.verify(token, "test-secret", JwtVerifyOptions().withNow(2000))) // expired
assertOk(jwt.verify(token, "test-secret", JwtVerifyOptions().withNow(2005).withLeeway(10)))
```

---

## Error Messages Reference

| Error | Cause |
| --- | --- |
| `"JWT signing secret must not be empty"` | `secret` passed to `sign`/`signBytes` is empty. |
| `"JWT verification secret must not be empty"` | `secret` passed to `verify`/`verifyBytes` is empty. |
| `"Invalid JWT format: expected 3 dot-separated segments"` | Token does not have exactly 3 `.`-separated parts. |
| `"Invalid JWT format: empty header or payload segment"` | Header or payload segment is empty. |
| `"Unsupported JWT algorithm '...': expected 'HS256'"` | Header `alg` is not `"HS256"`. |
| `"Invalid JWT signature"` | HMAC-SHA256 verification failed. |
| `"JWT token has expired"` | `now - leeway >= claims.exp`. |
| `"JWT token is not yet valid (nbf)"` | `now + leeway < claims.nbf`. |
| `"JWT 'iss' claim mismatch"` / `'aud'` / `'sub'` | Claim missing or did not match `JwtVerifyOptions`. |
| `"JWT '<claim>' claim must be ..."` | Registered claim in JSON payload has an invalid type. |

---

## Local Development

Run the unit tests:
```bash
pace check
pace test
```

Run the local example project:
```bash
cd example && pace run
```
