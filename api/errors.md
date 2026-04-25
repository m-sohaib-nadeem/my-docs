---
title: Errors
description: Error envelope and status codes
---

# Errors

All API errors share one envelope:

```json
{
  "error": {
    "code": "INVALID_TOKEN",
    "message": "The provided API token is malformed or expired.",
    "requestId": "req_01H8ZQ..."
  }
}
```

Always include `requestId` when reporting issues — it lets us trace the
request across every PoP.

## Status codes

| Code | Meaning              | When                                          |
| ---: | -------------------- | --------------------------------------------- |
|  400 | Bad request          | Body fails validation                         |
|  401 | Unauthorized         | Missing or invalid token                      |
|  403 | Forbidden            | Token valid but not scoped to this resource   |
|  404 | Not found            | Resource doesn't exist or you can't see it    |
|  409 | Conflict             | Conflicting state (duplicate slug, etc.)      |
|  429 | Too many requests    | Rate limit exceeded                           |
|  500 | Internal error       | Bug on our side — check status page           |

## Error codes

::accordion

::accordionItem{title="INVALID_TOKEN"}
The token is malformed, expired, or revoked. Generate a new one at
**Dashboard → Settings → API keys**.
::

::accordionItem{title="QUOTA_EXCEEDED"}
You've hit a plan limit (concurrency, bandwidth, custom domains). Upgrade or
wait for the next billing cycle.
::

::accordionItem{title="DEPLOY_LOCKED"}
A deploy is already in progress for this project. Subsequent deploys are
queued and will pick up the latest commit.
::

::

:::callout{type="tip"}
On 5xx responses, retry with exponential backoff. Our API supports the
standard `Retry-After` header.
:::
