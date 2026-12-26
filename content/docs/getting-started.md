---
title: Getting started
description: Run Leywn and send it your first requests.
group: Start
weight: 10
---

## Run it

```bash
docker run -p 4000:4000 -p 4443:4443 svenwal/leywn:latest
```

Port `4000` serves HTTP. Port `4443` serves HTTPS with a self-signed certificate generated at start, and accepts client certificates for [mutual TLS](/docs/tls-mtls/).

Open <http://localhost:4000> for the home page with its Swagger UI. A public instance runs at [leywn.org](https://leywn.org).

## First requests

```bash
# Is it up?
curl http://localhost:4000/health

# What did my client actually send?
curl -X POST "http://localhost:4000/echo/orders?debug=true" \
  -H "Content-Type: application/json" \
  -d '{"hello":"world"}'

# Give me an error
curl -i http://localhost:4000/status/503

# A mock API
curl "http://localhost:4000/mocks/marketplace/users?_limit=2"

# A chat completion, without a model
curl http://localhost:4000/ai/llm/openai/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-4o","messages":[{"role":"user","content":"Hi"}]}'
```

## Docker Compose

```yaml
services:
  leywn:
    image: svenwal/leywn:latest
    ports:
      - "4000:4000"
      - "4443:4443"
    environment:
      LEYWN_ECHO_MAX_BODY_BYTES: 65536
```

```bash
docker compose up
```

## Build from source

```bash
git clone https://github.com/svenwal/leywn.git
cd leywn
docker build -t leywn .
docker run -p 4000:4000 -p 4443:4443 leywn
```

Without Docker you need Elixir 1.18 or newer and Erlang/OTP 27 or newer:

```bash
mix deps.get
mix run --no-halt
```

## JSON or XML

Responses are JSON by default. Send `Accept: application/xml` for XML; both are pretty-printed.

```bash
curl -H "Accept: application/xml" http://localhost:4000/health
```

Streams (NDJSON), encoded or transformed text and images are returned as they are. The [AI mocks](/docs/ai/) speak their protocols' own formats. Set `LEYWN_ONLY_JSON=true` to switch XML off.
