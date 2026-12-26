---
title: MCP mocks
description: Mock Model Context Protocol servers for every revision, with tools, resources and prompts you name.
group: AI
weight: 30
since: "1.2.0"
---

These answer with canned data. For tools that do real work, use [Leywn's MCP server](/docs/mcp-server/).

| Revision | Endpoint | Transport |
|---|---|---|
| `2024-11-05` | `/ai/mcp/2024-11-05` | HTTP+SSE: `GET` opens the stream, `POST` to the announced address |
| `2025-03-26`, `2025-06-18`, `2025-11-25` | `/ai/mcp/{version}` | Streamable HTTP, stateless |
| `2026-07-28` | `/ai/mcp/2026-07-28` | no handshake; `server/discover`, per-request `_meta` and `Mcp-Method` / `Mcp-Name` headers |

`GET /ai/mcp` lists the supported revisions.

## List and call tools

```bash
curl http://localhost:4000/ai/mcp/2025-11-25 \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -H "echo-tools: get_weather,book_flight" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

```bash
curl http://localhost:4000/ai/mcp/2025-11-25 \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -H "echo-tools: get_weather" -H "echo-response: Sunny" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"get_weather","arguments":{}}}'
```

Without `echo-tools` there is one tool, `echo`; without `echo-prompts` one prompt, `greeting`; without `echo-resources` one resource, `leywn://resource/greeting`. `echo-response` is the text of every result.

Because the headers are sent with each request, configure your client to send the same `echo-tools` when listing and calling.

## The 2026-07-28 revision

```bash
curl http://localhost:4000/ai/mcp/2026-07-28 \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2026-07-28" -H "Mcp-Method: server/discover" \
  -d '{"jsonrpc":"2.0","id":1,"method":"server/discover","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}'
```

## Streams of the 2024-11-05 transport

This is the only transport that keeps state. At most `LEYWN_AI_MAX_SSE_STREAMS` (100) streams are open at once, each for `LEYWN_AI_SSE_TTL_SECONDS` (300).
