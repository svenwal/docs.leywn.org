---
title: Test data and utilities
description: Health, identifiers, random values, images, caller address, date and time.
group: HTTP and APIs
weight: 40
---

## Health

```bash
curl http://localhost:4000/health
# status, version and uptime
```

Use it for liveness and readiness probes.

## Identifiers

```bash
curl http://localhost:4000/uuid     # {"uuid":"6986f945-…"}
curl http://localhost:4000/guuid    # {"guuid":"{d3afb989-…}"}
```

## Random data

| Path | Returns |
|---|---|
| `/random` | one sample of every type |
| `/random/int` | integer from -32000 to 32000 |
| `/random/int/{lower}/{upper}` | integer in your range, inclusive |
| `/random/uint` | integer from 0 to 65535 |
| `/random/lorem-ipsum`, `/random/lorem-ipsum/{n}` | 1 to 32 paragraphs |
| `/random/name`, `/random/email` | from the bundled or your own lists |
| `/random/color` | RGB and hex |

```bash
curl http://localhost:4000/random/int/1/6
curl http://localhost:4000/random/lorem-ipsum/3
```

## Images

`/image/png`, `/image/jpeg`, `/image/gif`, `/image/webp` and `/image/svg` return the Leywn logo in that format.

`/image/color/{rgb}` and `/image/color/{rgb}/{width}/{height}` draw a solid PNG from a 3, 6 or 8 digit hex colour, up to 4096 pixels per side and 1 048 576 pixels in total.

```bash
curl -o logo.svg http://localhost:4000/image/svg
curl -o blue.png http://localhost:4000/image/color/0000ff/200/100
```

## Caller address

```bash
curl http://localhost:4000/ip
curl http://localhost:4000/ip/v4
curl http://localhost:4000/ip/v6
```

Behind a trusted proxy, `LEYWN_TRUST_FORWARD=true` takes the address from `X-Forwarded-For`.

## Date and time

UTC, or any IANA timezone. Unknown zones give `404`.

```bash
curl http://localhost:4000/date
curl http://localhost:4000/date/Europe/Berlin
curl http://localhost:4000/time/Asia/Tokyo
```
