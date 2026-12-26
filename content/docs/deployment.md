---
title: Deployment and security
description: Run Leywn behind a proxy or on Kubernetes, and know what to switch off on a shared instance.
group: Operate
weight: 10
---

## The image

A multi-stage build on Alpine: only the compiled release is in the final layer, about 38 MB. It runs as a non-root user (UID 1001, GID 0) and works with OpenShift's arbitrary user ids. Every request is logged to standard output.

## Behind a reverse proxy

```bash
docker run -p 4000:4000 \
  -e LEYWN_EXTERNAL_HTTPS_URL=https://leywn.example.com \
  -e LEYWN_TRUST_FORWARD=true \
  svenwal/leywn
```

`LEYWN_EXTERNAL_HTTPS_URL` puts the public address into OpenAPI and the Insomnia collections. Only set `LEYWN_TRUST_FORWARD` behind a proxy that writes `X-Forwarded-For`: the mock write rate limit is keyed on that address.

## Kubernetes

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: leywn
spec:
  replicas: 1
  selector:
    matchLabels: { app: leywn }
  template:
    metadata:
      labels: { app: leywn }
    spec:
      containers:
        - name: leywn
          image: svenwal/leywn:latest
          ports:
            - containerPort: 4000
            - containerPort: 4443
          readinessProbe:
            httpGet: { path: /health, port: 4000 }
          livenessProbe:
            httpGet: { path: /health, port: 4000 }
          securityContext:
            runAsNonRoot: true
            runAsUser: 1001
            allowPrivilegeEscalation: false
---
apiVersion: v1
kind: Service
metadata:
  name: leywn
spec:
  selector: { app: leywn }
  ports:
    - { name: http, port: 80, targetPort: 4000 }
    - { name: https, port: 443, targetPort: 4443 }
```

Mock writes and `2024-11-05` MCP streams live in the memory of one instance. With several replicas, use one, or sticky sessions.

## On a shared or public instance

Leywn is a demo and test backend. Before others can reach yours:

| Consider | Because |
|---|---|
| `LEYWN_MOCK_READONLY=true` | anyone could otherwise write to the mocks |
| `LEYWN_MCP_SERVER=false` | `/mcp` needs no credentials |
| leave `LEYWN_MTLS_IN_HEADER` unset | unless a proxy overwrites that header |
| `LEYWN_CORS_ORIGIN` | the default allows every origin |
| do not send real secrets | `/echo` returns every header, including `Authorization` |

## Limits

| What | Limit |
|---|---|
| Echoed or transformed body | 64 KB (`LEYWN_ECHO_MAX_BODY_BYTES`) |
| Delay | 30 s, 250 at once |
| Stream | 100 lines |
| Mock writes | rate limited, size limited, expire after 300 s |
| AI request body | 256 KiB |
| Open MCP streams | 100, for 300 s each |

All settings are listed under [Configuration](/docs/configuration/).
