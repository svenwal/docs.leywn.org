---
title: AI mocks
linkTitle: Overview
description: Canned LLM, MCP, A2A and AG-UI servers to test AI clients, agents and gateways without a model or a bill.
group: AI
weight: 10
since: "1.2.0"
---

| Base path | Speaks |
|---|---|
| `/ai/llm/openai`, `/ai/llm/azure`, `/ai/llm/mistral` | OpenAI-style APIs |
| `/ai/llm/anthropic` | Anthropic Messages |
| `/ai/llm/gemini` | Google Gemini |
| `/ai/llm/ollama` | Ollama |
| `/ai/mcp/{version}` | [Model Context Protocol](/docs/ai-mcp/) |
| `/ai/a2a`, `/ai/agui` | [Agent2Agent and AG-UI](/docs/ai-agents/) |

Unless told otherwise, the answer is `Hello, I am an artificial intelligence`.

## Prefixes

Every endpoint also exists behind a requirement, to test how credentials travel through your stack.

| Prefix | Requires |
|---|---|
| `/ai/…` | nothing |
| `/ai/jwt/…` | a well-formed JWT as `Authorization: Bearer` (signature and expiry are not checked) |
| `/ai/key-auth/…` | the key `my-key` in `apikey`, `x-api-key`, `api-key`, `x-goog-api-key`, a Bearer token, or a `key`, `apikey`, `api_key` or `api-key` query parameter |
| `/ai/x402/…` | a [mock payment](/docs/ai-x402/) |

```bash
curl http://localhost:4000/ai/key-auth/llm/openai/v1/models \
  -H "Authorization: Bearer my-key"
```

## Control headers

Steer the answer per request. Text values may be percent-encoded, which is how you send line breaks.

| Header | Effect | Limit |
|---|---|---|
| `echo-response` | the answer text | 4096 bytes |
| `echo-latency` | delay in ms: `500` or `200-800` | 30 000 ms |
| `echo-status` | fail with this status, in the protocol's error format | 400–599 |
| `echo-tool-call`, `echo-tool-arguments` | answer with a tool call; arguments are a JSON object | |
| `echo-usage` | token usage to report, `<input>,<output>` | 0–10 000 000 |
| `echo-tools`, `echo-resources`, `echo-prompts` | MCP listings, comma separated | 50 entries of 128 bytes |
| `echo-x402-amount` | x402 price | 20 digits |

```bash
curl http://localhost:4000/ai/llm/openai/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "echo-response: Bonjour" -H "echo-latency: 200-800" -H "echo-usage: 12,34" \
  -d '{"model":"gpt-4o","messages":[{"role":"user","content":"Hi"}]}'
```

## Strict validation

Requests are checked against their protocol (required fields, types and headers) and refused if they do not comply. Unknown fields are allowed, so newer SDKs keep working.

```bash
curl -i http://localhost:4000/ai/llm/openai/v1/chat/completions \
  -H "Content-Type: application/json" -d '{"model":"gpt-4o"}'   # 400: messages is required
```

`LEYWN_STRICT_AI_VALIDATION=false` turns the checks off. Authentication, payment and size limits always apply.

## Limits

Request bodies are limited to `LEYWN_AI_MAX_BODY_BYTES` (256 KiB) and 64 levels of JSON nesting. Per response: 64 embedding inputs, 4096 dimensions, 65 536 values, 8 chat choices and 4 images.

The full operation list is in the Swagger UI at `/docs/ai`, and as OpenAPI at `/openapi-ai.json`.
