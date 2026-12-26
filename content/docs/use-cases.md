---
title: Recipes
description: Common ways to put Leywn to work.
group: Operate
weight: 20
---

## Does my gateway forward or strip headers?

```bash
curl -u basic:password http://localhost:4000/auth/basic-auth | jq .headers
curl -H "apikey: my-key" http://localhost:4000/auth/api-key | jq .headers
```

Route your gateway to Leywn and compare what arrives with what you sent.

## Do retries and circuit breakers work?

```bash
curl -i http://localhost:4000/status/503
curl -i http://localhost:4000/chaos-engineering/50/0/0/0
```

## Do timeouts fire?

```bash
curl --max-time 2 http://localhost:4000/delay/5000
```

## Does my XML consumer cope?

```bash
curl -H "Accept: application/xml" http://localhost:4000/echo
```

## Does my AI gateway handle provider errors?

Put it in front of `/ai/llm/…` and force the failure per request:

```bash
curl -i http://localhost:4000/ai/llm/openai/v1/chat/completions \
  -H "Content-Type: application/json" -H "echo-status: 429" \
  -d '{"model":"gpt-4o","messages":[{"role":"user","content":"Hi"}]}'
```

Token-based rate limits can be driven with `echo-usage`, and timeouts with `echo-latency`.

## Test data for load tests

```bash
for i in $(seq 10); do curl -s http://localhost:4000/uuid | jq -r .uuid; done
curl -s http://localhost:4000/random/lorem-ipsum/2 | jq -r '.paragraphs[]'
```
