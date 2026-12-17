# jwt

Pure-Pace **RFC 7519 JSON Web Token (JWT)** `HS256` signing, constant-time verification, and claims validation — zero native dependencies.

## Installation

```bash
pace add jwt
```

## Quickstart

```pace
import jwt as jwt
import jwt { JwtClaims, JwtVerifyOptions }

fn main() {
    let secret = "super-secret-signing-key"
    let claims = JwtClaims()
        .withSub("user_42")
        .withIss("api.pace.dev")
        .withExpiresIn(3600)
        .withClaim("role", "admin")

    let token = jwt.sign(claims, secret)!
    let opts = JwtVerifyOptions().withIssuer("api.pace.dev")
    let verified = jwt.verify(token, secret, opts)!

    println("sub=${verified.claims.sub ?? ""}")
    println("role=${verified.claims.getString("role") ?? ""}")
}
```

## API Overview

### Functions (`import jwt as jwt`)
- `sign(claims: JwtClaims, secret: string, kid: string? = null) -> Result<string, string>` — Signs claims with `HS256`.
- `signBytes(claims: JwtClaims, secret: Bytes, kid: string? = null) -> Result<string, string>` — Signs claims with raw key bytes.
- `verify(token: string, secret: string, options: JwtVerifyOptions = JwtVerifyOptions()) -> Result<JwtToken, string>` — Verifies `HS256` signature in constant time and validates registered claims (`exp`, `nbf`, `iss`, `aud`, `sub`).
- `verifyBytes(token: string, secret: Bytes, options: JwtVerifyOptions = JwtVerifyOptions()) -> Result<JwtToken, string>` — Same as `verify`, using raw key bytes.
- `decodeUnverified(token: string) -> Result<JwtToken, string>` — Parses header and claims **without** verifying the signature or timestamps.

### Classes
- `JwtHeader` — `alg`, `typ`, `kid`.
- `JwtClaims` — Registered fields (`sub`, `iss`, `aud`, `exp`, `nbf`, `iat`, `jti`), `.withSub()`, `.withIss()`, `.withAud()`, `.withExp()`, `.withExpiresIn(seconds)`, `.withNbf()`, `.withIat()`, `.withJti()`, `.withClaim(k, v)`, `.getString(k)`, `.getInt(k)`, `.getFloat(k)`, `.getBool(k)`, `.get(k)`.
- `JwtVerifyOptions` — `.withLeeway(seconds)`, `.withIssuer(iss)`, `.withAudience(aud)`, `.withSubject(sub)`, `.withValidateExp(bool)`, `.withValidateNbf(bool)`, `.withNow(epochSeconds)`.
- `JwtToken` — `header`, `claims`, `rawHeader`, `rawPayload`, `signature`, `.isExpired(nowSeconds?, leewaySeconds?)`, `.expiresIn(nowSeconds?)`.
- `JwtStringExt` (`import jwt { JwtStringExt }`) — `.decodeJwtUnverified()`, `.verifyJwt(secret, options?)`, `.verifyJwtBytes(secret, options?)`.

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
