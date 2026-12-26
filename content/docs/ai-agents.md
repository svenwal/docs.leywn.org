---
title: A2A and AG-UI
description: A mock Agent2Agent agent (1.0 and 0.3) and an AG-UI event stream.
group: AI
weight: 40
since: "1.2.0"
---

## Agent2Agent

The agent lives at `/ai/a2a` and speaks JSON-RPC (1.0 and 0.3) and the HTTP+JSON binding (1.0).

```bash
# The agent card is readable without credentials, under every prefix
curl http://localhost:4000/ai/a2a/.well-known/agent-card.json
```

```bash
curl http://localhost:4000/ai/a2a \
  -H "Content-Type: application/json" -H "A2A-Version: 1.0" \
  -d '{"jsonrpc":"2.0","id":1,"method":"SendMessage","params":{"message":{"messageId":"m1","role":"ROLE_USER","parts":[{"text":"Hi"}]}}}'
```

A missing `A2A-Version` header means 0.3, as the specification says:

```bash
curl http://localhost:4000/ai/a2a \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"message/send","params":{"message":{"kind":"message","messageId":"m1","role":"user","parts":[{"kind":"text","text":"Hi"}]}}}'
```

HTTP+JSON offers `message:send`, `message:stream`, `tasks`, `tasks/{id}`, `:cancel`, `:subscribe` and `extendedAgentCard`:

```bash
curl http://localhost:4000/ai/a2a/tasks -H "A2A-Version: 1.0"
```

No tasks are stored: any id starting with `task-` is a finished task. Push notifications are refused, so Leywn never calls a URL you supply.

## AG-UI

`POST /ai/agui` answers a run as server-sent events, from `RUN_STARTED` to `RUN_FINISHED`.

```bash
curl -N http://localhost:4000/ai/agui \
  -H "Content-Type: application/json" \
  -d '{"threadId":"t1","runId":"r1","messages":[{"id":"1","role":"user","content":"Hi"}]}'
```

With `echo-tool-call`, the run emits `TOOL_CALL_START`, `TOOL_CALL_ARGS` and `TOOL_CALL_END` instead of text.
