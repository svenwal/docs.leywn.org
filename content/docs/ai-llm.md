---
title: LLM providers
description: Point an OpenAI, Azure, Mistral, Anthropic, Gemini or Ollama client at Leywn.
group: AI
weight: 20
since: "1.2.0"
---

A `POST` to a provider's base path is its main chat operation. Streaming follows each provider: server-sent events, or NDJSON for Ollama (on by default there). Embeddings are deterministic, and image generation returns the Leywn logo.

## OpenAI

Base URL for SDKs: `http://localhost:4000/ai/llm/openai/v1`. Operations: chat completions, responses, embeddings, image generations and models.

```bash
curl -N http://localhost:4000/ai/llm/openai/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-4o","stream":true,"messages":[{"role":"user","content":"Hi"}]}'
```

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:4000/ai/llm/openai/v1", api_key="unused")
reply = client.chat.completions.create(
    model="gpt-4o", messages=[{"role": "user", "content": "Hi"}])
print(reply.choices[0].message.content)
```

## Azure OpenAI

Base path `/ai/llm/azure`, with `openai/deployments/{deployment}/…?api-version=` and `openai/v1/…`.

```bash
curl "http://localhost:4000/ai/llm/azure/openai/deployments/my-gpt/chat/completions?api-version=2024-10-21" \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hi"}]}'
```

## Mistral

Base path `/ai/llm/mistral/v1`: chat completions, embeddings and models.

```bash
curl http://localhost:4000/ai/llm/mistral/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"mistral-small-latest","messages":[{"role":"user","content":"Hi"}]}'
```

## Anthropic

Base URL for SDKs: `http://localhost:4000/ai/llm/anthropic`. Operations: messages, token counting and models. As with the real API, `anthropic-version` is required.

```bash
curl http://localhost:4000/ai/llm/anthropic/v1/messages \
  -H "anthropic-version: 2023-06-01" -H "Content-Type: application/json" \
  -d '{"model":"claude-sonnet-5","max_tokens":100,"messages":[{"role":"user","content":"Hi"}]}'
```

## Gemini

`models/{model}:generateContent`, `:streamGenerateContent`, `:countTokens`, `:embedContent` and `:batchEmbedContents` under `/ai/llm/gemini/v1beta` (or `v1`).

```bash
curl http://localhost:4000/ai/llm/gemini/v1beta/models/gemini-2.5-flash:generateContent \
  -H "Content-Type: application/json" \
  -d '{"contents":[{"role":"user","parts":[{"text":"Hi"}]}]}'
```

## Ollama

`api/chat`, `api/generate`, `api/embed`, `api/tags` and `api/version` under `/ai/llm/ollama`.

```bash
curl http://localhost:4000/ai/llm/ollama/api/chat \
  -H "Content-Type: application/json" \
  -d '{"model":"llama3.2","stream":false,"messages":[{"role":"user","content":"Hi"}]}'
```

## Tool calls

Name a tool and the model asks for it. When your client sends the tool result back, the answer is text again, so a full agent loop terminates.

```bash
curl http://localhost:4000/ai/llm/openai/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "echo-tool-call: get_weather" -H 'echo-tool-arguments: {"city":"Bonn"}' \
  -d '{"model":"gpt-4o","messages":[{"role":"user","content":"Weather?"}]}'
```

## Simulated failures

```bash
curl -i http://localhost:4000/ai/llm/anthropic/v1/messages \
  -H "anthropic-version: 2023-06-01" -H "Content-Type: application/json" \
  -H "echo-status: 429" \
  -d '{"model":"claude-sonnet-5","max_tokens":100,"messages":[{"role":"user","content":"Hi"}]}'
```

The error body has the provider's own shape, and `429`, `503` and `529` carry `Retry-After`. A request that is itself invalid is still reported as invalid.
