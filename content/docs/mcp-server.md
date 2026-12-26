---
title: Leywn's MCP server
linkTitle: MCP server
description: Give an LLM or agent Leywn's features as real tools over the Model Context Protocol.
group: Tooling
weight: 10
since: "1.2.0"
---

Point an MCP client at `/mcp`. These are real tools, unlike the canned ones in the [MCP mocks](/docs/ai-mcp/). The endpoint speaks Streamable HTTP in every current revision.

## Connect

```bash
claude mcp add --transport http leywn http://localhost:4000/mcp
```

Other clients take the same URL. To look at it by hand:

```bash
curl http://localhost:4000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"hash","arguments":{"algorithm":"sha256","text":"Leywn"}}}'
```

## Tools

| Tool | Does |
|---|---|
| `generate_uuid`, `random_value` | identifiers and random test data |
| `current_time`, `caller_ip`, `server_health` | time in any timezone, caller address, status |
| `hash`, `encode`, `decode`, `format_text` | SHA-256/MD5, Base64/hex/URL/ROT13/JWT, JSON/YAML/XML and case conversion |
| `echo_request` | what the server received, handy for seeing what a gateway adds |
| `color_image`, `delay` | a PNG (up to 512 px), a pause (up to 5 s) |
| `mock_list_apis`, `mock_describe`, `mock_read` | explore the mock APIs |
| `mock_create`, `mock_update`, `mock_delete` | change them (absent when `LEYWN_MOCK_READONLY=true`) |

## Security

The server needs no credentials, like the HTTP endpoints behind it, so anyone who reaches it can also create, change and delete mock records. Every limit of those endpoints applies to the tools, including the mock write rate limit.

- `LEYWN_MOCK_READONLY=true` removes the write tools.
- `LEYWN_MCP_SERVER=false` removes the endpoint.
- When `LEYWN_CORS_ORIGIN` names an origin, requests from other browser origins get `403`.
