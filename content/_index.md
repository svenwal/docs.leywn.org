---
title: Home
---

## What it does

- [Mirror your requests](/docs/http-behaviour/) See the exact method, headers, query and body that arrived, including whatever your proxy added on the way.
- [Check credentials](/docs/authentication/) Basic auth, API key, JWT, JWT exchange and mutual TLS, ready to point a gateway at.
- [Misbehave on purpose](/docs/http-behaviour/#chaos-engineering) Any status code, delays, streams and random faults to exercise retries and timeouts.
- [Mock REST APIs](/docs/mocking/) Drop a JSON file in a folder and get CRUD, filtering, paging and an OpenAPI document.
- [Stand in for AI services](/docs/ai/) OpenAI, Anthropic, Gemini, Ollama, MCP, A2A, AG-UI and x402, without a model or an API bill.
- [Serve your agents](/docs/mcp-server/) Leywn's own features as tools over the Model Context Protocol.

## Why

Demos and tests of API gateways, proxies, clients and agents need something behind them. Real backends are slow to set up, cost money, fail for reasons of their own and never fail when you want them to. Leywn is that something: predictable, scriptable and safe to run anywhere.

- [Small](/docs/deployment/) Written in Elixir, shipped as a container of about 38 MB that runs as a non-root user.
- [Documented by itself](/docs/openapi-insomnia/) A live Swagger UI, OpenAPI documents and Insomnia collections that test their own results.
- [Bounded](/docs/deployment/#limits) Every input and every piece of state has a limit, so a demo instance stays up.
