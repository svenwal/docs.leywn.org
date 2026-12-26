---
title: TLS and mTLS
description: HTTPS out of the box, client certificate authentication, your own certificates and proxy mode.
group: HTTP and APIs
weight: 30
---

## HTTPS

Port `4443` (`LEYWN_TLS_PORT`) serves everything over TLS. A fresh CA, server certificate and client certificate are generated at every start and kept in memory.

```bash
curl -k https://localhost:4443/health
```

To use your own server certificate, set both `LEYWN_TLS_SERVER_CRT` and `LEYWN_TLS_SERVER_KEY` to the PEM contents. An expired certificate causes a warning; an invalid one stops startup.

## Mutual TLS

`/auth/mtls` accepts only callers that present a certificate signed by Leywn's CA. Download the generated client certificate first:

```bash
curl -k https://localhost:4443/auth/mtls/get-client-cert \
  | python3 -c "
import sys, json
d = json.load(sys.stdin)
open('client.pem','w').write(d['cert_pem'])
open('client.key','w').write(d['key_pem'])
"

curl -k --cert client.pem --key client.key https://localhost:4443/auth/mtls
```

The response includes `client_dn` and `client_ca`.

To use your own client certificate, set `LEYWN_MTLS_CERT` (PEM, optionally with its chain) and `LEYWN_MTLS_KEY`. Leywn then serves those at `get-client-cert` and trusts the issuing CA.

## Behind a proxy

When a proxy or load balancer terminates TLS and forwards the certificate in a header, name that header:

```bash
docker run -e LEYWN_MTLS_IN_HEADER=X-Client-Cert -p 4000:4000 svenwal/leywn
```

```bash
CERT=$(python3 -c "import urllib.parse; print(urllib.parse.quote(open('client.pem').read()))")
curl http://localhost:4000/auth/mtls -H "X-Client-Cert: $CERT"
```

With Nginx: `proxy_set_header X-Client-Cert $ssl_client_escaped_cert;`

> In header mode Leywn checks that the value is a certificate but does **not** verify it against a CA: it trusts the proxy to have done that. Use it only behind a proxy that overwrites or strips the header on every request, never on an instance that can be reached directly.
