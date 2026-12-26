---
title: OpenAPI and Insomnia
description: Explore in the browser, import the specification, or run a collection that tests itself.
group: Tooling
weight: 20
---

## Swagger UI and OpenAPI

| Path | Content |
|---|---|
| `/`, `/docs` | home page with Swagger UI for everything |
| `/openapi.json` | OpenAPI 3.0 for everything |
| `/docs/ai`, `/openapi-ai.json` | the AI endpoints only |
| `/docs/mocks/{mock}`, `/mocks/{mock}/openapi.json` | one [mock API](/docs/mocking/) |

The first server entry is the address you loaded the document from, so "Try it out" calls the same instance.

The Swagger UI pages load their script and style sheet from unpkg.com, so your browser needs to reach it. The specification files work without.

## Insomnia collections

| Path | Content |
|---|---|
| `/request-collection` | every endpoint |
| `/request-collection/ai` | AI mocks and the MCP server |

```bash
curl -o leywn.insomnia.json http://localhost:4000/request-collection
```

Import the file into Insomnia. Every request has an after-response script that checks the result, so **Run collection** works as a smoke test of the instance and of whatever you put in front of it. Change the `base_url` environment variable to run it through your gateway.

With the bundled mocks one full run makes 27 writes, so a third run within a minute hits the default write rate limit (`LEYWN_MOCK_WRITE_RATE_LIMIT`, 60).
