---
title: Authentication
description: Basic auth, API keys, JWT and token exchange. Success returns the echo payload, failure returns 401.
group: HTTP and APIs
weight: 20
---

A successful call adds `authenticated: true` and `auth_type` to the [echo](/docs/http-behaviour/#echo) response, so you also see what your gateway forwarded.

> These endpoints exist to test clients and gateways. Their credentials are public by design; do not use them to protect anything.

## Basic authentication

The default credentials are `basic` / `password`.

```bash
curl -u basic:password http://localhost:4000/auth/basic-auth
curl -i http://localhost:4000/auth/basic-auth            # 401 with WWW-Authenticate
```

Choose your own in the path:

```bash
curl -u alice:secret http://localhost:4000/auth/basic-auth/alice/secret
```

## API key

The default is the header `apikey` with the value `my-key`.

```bash
curl -H "apikey: my-key" http://localhost:4000/auth/api-key
```

Header name and value can also come from the path:

```bash
curl -H "X-Api-Token: supersecret" \
  http://localhost:4000/auth/api-key/X-Api-Token/supersecret
```

## JWT

`/auth/jwt` takes `Authorization: Bearer <token>` and returns the decoded header and claims. The token must be well formed; **its signature and expiry are not checked**.

```bash
TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyMTIzIiwibmFtZSI6IkFsaWNlIn0.signature"
curl -H "Authorization: Bearer $TOKEN" http://localhost:4000/auth/jwt
```

```json
{
  "authenticated": true,
  "auth_type": "jwt",
  "jwt_header": { "alg": "HS256", "typ": "JWT" },
  "claims": { "sub": "user123", "name": "Alice" }
}
```

## JWT exchange

`/auth/jwt/exchange` accepts a JWT and issues a new HS256 token carrying the original claims plus `iss: "leywn"`, `iat` and a fresh `jti`.

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:4000/auth/jwt/exchange
```

The new token is in `exchanged_token`.

## Client certificates

See [TLS and mTLS](/docs/tls-mtls/). Credentials for the AI mocks are described under [AI mocks](/docs/ai/#prefixes).
