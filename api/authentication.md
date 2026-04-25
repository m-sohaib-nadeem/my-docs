---
title: Authentication
description: Authenticate API requests with bearer tokens
---

# Authentication

The Acme API uses bearer-token auth. Every request needs:

```
Authorization: Bearer <your-api-key>
```

## Getting a key

Generate keys at **Dashboard → Settings → API keys**. Each key is scoped to:

- A single project, **or**
- An entire organization (admin only)

:::callout{type="warning"}
Treat API keys like passwords. They're shown **once** at creation — store them
in a secret manager.
:::

## Example request

```bash
curl https://api.acme.example.com/v1/services \
  -H "Authorization: Bearer ${ACME_API_KEY}"
```

## Token lifetimes

| Type            | Lifetime          | Rotation                              |
| --------------- | ----------------- | ------------------------------------- |
| Personal token  | 90 days           | Auto-rotate via dashboard             |
| Project token   | No expiry         | Manual revoke + recreate              |
| Deploy token    | 24 hours          | Issued by CI, refreshed each pipeline |

## Revoking

```bash
acme tokens revoke <token-id>
```

Revocation propagates to every PoP within ~5 seconds.
