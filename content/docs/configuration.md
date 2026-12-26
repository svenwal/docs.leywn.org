---
title: Configuration
description: Every environment variable, with its default.
group: Start
weight: 20
---

All settings are environment variables starting with `LEYWN_`.

```bash
docker run -e LEYWN_PORT=8080 -e LEYWN_TLS_PORT=8443 \
  -p 8080:8080 -p 8443:8443 svenwal/leywn
```

## Listeners and TLS

| Variable | Default | Description |
|---|---|---|
| `LEYWN_PORT` | `4000` | HTTP listen port |
| `LEYWN_TLS_PORT` | `4443` | HTTPS / mTLS listen port |
| `LEYWN_TLS_SERVER_CRT` | _(unset)_ | PEM-encoded server certificate for the HTTPS listener; if set together with `LEYWN_TLS_SERVER_KEY`, used instead of the auto-generated one (expired → warning, invalid → error) |
| `LEYWN_TLS_SERVER_KEY` | _(unset)_ | PEM-encoded private key matching `LEYWN_TLS_SERVER_CRT` |
| `LEYWN_MTLS_CERT` | _(unset)_ | PEM-encoded client certificate (and optional CA chain) to use instead of the auto-generated one; served at `/auth/mtls/get-client-cert` and automatically trusted by the mTLS listener |
| `LEYWN_MTLS_KEY` | _(unset)_ | PEM-encoded private key matching `LEYWN_MTLS_CERT` |
| `LEYWN_MTLS_IN_HEADER` | _(unset)_ | When set to a header name, read the client certificate PEM from that header instead of the TLS handshake (see [proxy mode](/docs/tls-mtls/#behind-a-proxy)) |

## Behind a proxy

| Variable | Default | Description |
|---|---|---|
| `LEYWN_TRUST_FORWARD` | _(unset)_ | When set to `true`, derive the caller IP from the `X-Forwarded-For` header instead of the socket address (a value that is not a valid IP address is ignored). Only enable behind a proxy that sets this header — it is also what the mock write rate limit is keyed on |
| `LEYWN_EXTERNAL_HTTP_URL` | _(unset)_ | Public HTTP base URL when running behind a reverse proxy; used in the OpenAPI `servers` list and the Insomnia collection |
| `LEYWN_EXTERNAL_HTTPS_URL` | _(unset)_ | Public HTTPS base URL when running behind a reverse proxy; preferred over the HTTP one |
| `LEYWN_CORS_ORIGIN` | `*` | Value of the `Access-Control-Allow-Origin` response header. When set to a specific origin, `Vary: Origin` is sent as well |

## Behaviour

| Variable | Default | Description |
|---|---|---|
| `LEYWN_ECHO_MAX_BODY_BYTES` | `65536` | Maximum request body size echoed back (64 KB) |
| `LEYWN_ECHO_ON_HOME` | _(unset)_ | When set to `true`, serve echo output on `/` instead of the HTML home page |
| `LEYWN_ONLY_JSON` | _(unset)_ | When set to `true`, disable XML content negotiation and always return JSON regardless of the `Accept` header |
| `LEYWN_MAX_CONCURRENT_DELAYS` | `250` | Maximum number of requests that may be deliberately sleeping at once (`/delay` and the latency of `/chaos-engineering`). Requests over the ceiling get `503` with `Retry-After`. Each listener accepts 1 000 connections, so the default leaves most of them free for everything else |
| `LEYWN_NAMES_FILE` | `priv/names.txt` | Path to the name list backing `/random/name` and `/random/email` (one name per line, `#` comments allowed) |
| `LEYWN_EMAIL_DOMAINS_FILE` | `priv/email_domains.txt` | Path to the domain list backing `/random/email` (one domain per line) |

## AI and MCP

| Variable | Default | Description |
|---|---|---|
| `LEYWN_MCP_SERVER` | `true` | Set to `false` to remove the [MCP server](/docs/mcp-server/) at `/mcp` |
| `LEYWN_STRICT_AI_VALIDATION` | `true` | Set to `false` to accept AI requests that do not comply with their protocol (see [AI mocks](/docs/ai/)) |
| `LEYWN_AI_MAX_BODY_BYTES` | `262144` | Maximum request body on `/ai` endpoints (256 KiB) |
| `LEYWN_BODY_TIMEOUT_MS` | `10000` | Time a request body has to arrive completely, otherwise `408` |
| `LEYWN_AI_MAX_SSE_STREAMS` | `100` | Maximum open MCP `2024-11-05` streams |
| `LEYWN_AI_SSE_TTL_SECONDS` | `300` | Lifetime of an MCP `2024-11-05` stream |

`LEYWN_TLS_SERVER_CRT` and `LEYWN_TLS_SERVER_KEY` must be set together; setting only one stops startup. The name and domain files are read once, so replacing them needs a restart.

## Mock APIs

The [mock APIs](/docs/mocking/) accept writes and keep state for a while, so they carry their own limits.

| Variable | Default | Description |
|---|---|---|
| `LEYWN_MOCKS_DIR` | `priv/mocks` | Directory scanned at startup; each subfolder becomes one mock |
| `LEYWN_MOCK_READONLY` | _(unset)_ | When set to `true`, only `GET` is served and no state is ever created |
| `LEYWN_MOCK_ENTRY_TTL_SECONDS` | `300` | Seconds after which a written record — or a deletion — is forgotten |
| `LEYWN_MOCK_MAX_NEW_ENTRIES` | `100` | Maximum changes held per mock; further writes return `507` |
| `LEYWN_MOCK_MAX_OVERLAY_BYTES` | `1048576` | Total bytes of held changes across all mocks (1 MiB) |
| `LEYWN_MOCK_WRITE_RATE_LIMIT` | `60` | Mutating requests per minute, per client IP |
| `LEYWN_MOCK_WRITE_RATE_LIMIT_GLOBAL` | `600` | Mutating requests per minute across all clients |
| `LEYWN_MOCK_RATE_BUCKETS` | `10000` | Per-IP rate-limit rows tracked before falling back to the global budget alone |
| `LEYWN_MOCK_MAX_BODY_BYTES` | `16384` | Maximum body accepted by a mutating mock request (16 KB) |
| `LEYWN_MOCK_MAX_DEPTH` | `16` | Maximum nesting depth of a write body |
| `LEYWN_MOCK_MAX_KEYS` | `100` | Maximum keys in any single object of a write body |
| `LEYWN_MOCK_MAX_PAGE_SIZE` | `200` | Maximum records returned by one collection read |
| `LEYWN_MOCK_MAX_FILTERS` | `10` | Maximum query parameters honoured as field filters |
| `LEYWN_MOCK_MAX_FILE_BYTES` | `8388608` | Maximum size of a mock's JSON file (8 MiB); larger files are skipped with a warning |
| `LEYWN_MOCK_MAX_MOCKS` | `50` | Maximum number of mocks loaded from the directory |
| `LEYWN_MOCK_MAX_COLLECTIONS` | `100` | Maximum collections within a single mock |
