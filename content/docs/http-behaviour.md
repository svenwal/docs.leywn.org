---
title: Echo and HTTP behaviour
description: Mirror requests, choose status codes, add delays, stream responses and inject faults.
group: HTTP and APIs
weight: 10
---

## Echo

`/echo` and `/echo/{any/path}` accept every method and return what arrived: method, scheme, host, port, path, query parameters, headers, caller address and body. `/anything` is an alias.

```bash
curl -X POST "http://localhost:4000/echo/foo/bar?hello=world" \
  -H "Content-Type: application/json" \
  -d '{"message": "test"}'
```

```json
{
  "method": "POST",
  "scheme": "http",
  "host": "localhost",
  "port": 4000,
  "path": "/echo/foo/bar",
  "path_info": ["foo", "bar"],
  "query_string": "hello=world",
  "query_params": { "hello": "world" },
  "headers": { "content-type": "application/json", "host": "localhost:4000" },
  "remote_ip": "127.0.0.1",
  "body": {
    "present": true,
    "bytes": 19,
    "truncated": false,
    "utf8": true,
    "included": true,
    "body": "{\"message\": \"test\"}"
  },
  "timestamp_unix_ms": 1700000000000
}
```

A header sent once is a string; only a repeated header becomes a list. Bodies above `LEYWN_ECHO_MAX_BODY_BYTES` (64 KB) are reported with `truncated: true` and not included, and binary bodies are left out.

## Status codes

`/status/{code}` answers with any status from 100 to 599. 1xx, 204 and 304 have no body; all others return `{"status": <code>}`.

```bash
curl -i http://localhost:4000/status/418
curl -i http://localhost:4000/status/503
```

## Delay

`/delay/{ms}` waits 0 to 30 000 ms before answering. At most `LEYWN_MAX_CONCURRENT_DELAYS` (250) requests wait at once; further ones get `503` with `Retry-After`.

```bash
curl http://localhost:4000/delay/2000
```

## Streaming

`/stream/{n}` sends up to 100 lines of NDJSON with chunked transfer encoding, one object per chunk.

```bash
curl -N http://localhost:4000/stream/5
```

## Chaos engineering

`/chaos-engineering` is an echo that sometimes fails: a random 4xx or 5xx status, a response cut off so that its JSON is invalid, or extra latency.

The path form is `/chaos-engineering/{error %}/{mangled %}/{latency %}/{max latency ms}`:

```bash
curl http://localhost:4000/chaos-engineering/10/10/20/2000
```

Or set the same values as headers:

```bash
curl http://localhost:4000/chaos-engineering \
  -H "X-Chaos-Error-Percentage: 50" \
  -H "X-Chaos-Mangled-Percentage: 0" \
  -H "X-Chaos-Latency-Percentage: 100" \
  -H "X-Chaos-Maximum-Latency: 500"
```

Responses carry a `_chaos` field with the settings used and the latency actually added.
