---
title: Format, encode and hash
description: POST a body and get it back reformatted, converted, encoded or hashed.
group: HTTP and APIs
weight: 50
---

Request bodies are limited to `LEYWN_ECHO_MAX_BODY_BYTES` (64 KB).

## Format

| Path | Does |
|---|---|
| `/format/json`, `/format/yaml`, `/format/xml` | re-indent; `422` if the input does not parse |
| `/format/camelCase`, `/format/kebab-case`, `/format/snake_case` | convert the naming style |
| `/format/toUpper`, `/format/toLower` | change case |
| `/format/collapse-lines` | collapse runs of blank lines |

```bash
curl -X POST http://localhost:4000/format/json \
  -H "Content-Type: application/json" -d '{"b":2,"a":1}'

curl -X POST http://localhost:4000/format/yaml \
  -H "Content-Type: text/plain" \
  --data-binary $'person:\n    name: Bob\n    age:   25'

curl -X POST http://localhost:4000/format/snake_case -d 'myVariableName'
# my_variable_name
```

Nesting is limited (64 levels for JSON, 100 for XML, and 10 000 nodes after alias expansion for YAML), so small documents cannot be made expensive.

## Encode and decode

`base64`, `url`, `hex` and `rot13` work in both directions under `/encode/…` and `/decode/…`.

```bash
curl -X POST http://localhost:4000/encode/base64 -d "hello world"
# aGVsbG8gd29ybGQ=
curl -X POST http://localhost:4000/decode/base64 -d "aGVsbG8gd29ybGQ="
```

`/decode/jwt` shows a token's header and payload without verifying it:

```bash
curl -X POST http://localhost:4000/decode/jwt \
  -d "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyMSJ9.sig"
```

## Hash

```bash
curl -X POST http://localhost:4000/hash/sha256 -d "hello world"
curl -X POST http://localhost:4000/hash/md5 -d "hello world"
```

The answer holds `hash`, `algorithm` and `input_bytes`.
