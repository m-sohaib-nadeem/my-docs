---
title: Configuration
description: Project settings, environments, and secrets
---

# Configuration

Acme projects are configured through `acme.config.ts` (committed) and
environment-specific overrides (managed via the dashboard or CLI).

## Environments

Acme ships three environments by default:

::cardGroup{cols="3"}

::card{title="dev" icon="hammer"}
Used by `acme dev` locally. Hot-reloading.
::

::card{title="preview" icon="eye"}
One per pull request. Shareable URL.
::

::card{title="prod" icon="rocket"}
Tied to your `main` branch. Custom domains attach here.
::

::

## Secrets

Set secrets via the CLI — they're encrypted at rest and only decrypted at
runtime on the PoP serving the request:

```bash
acme secret set DATABASE_URL "postgres://..."
acme secret set --env preview DATABASE_URL "postgres://..."
```

:::callout{type="danger"}
**Never commit secrets to the repo.** Acme refuses to deploy if it detects a
plaintext token in `acme.config.ts`.
:::

## Custom domains

::accordion

::accordionItem{title="Adding a domain"}
1. Go to **Project → Domains → Add**.
2. Enter your domain (e.g. `docs.yourcompany.com`).
3. Add the CNAME record we show you to your DNS provider.
4. We'll auto-issue a TLS certificate within ~60s of verification.
::

::accordionItem{title="Apex domains"}
For root domains (`yourcompany.com` with no subdomain), use ALIAS or ANAME
records, or set up Acme as your DNS provider entirely.
::

::accordionItem{title="Wildcard domains"}
Available on Team plan and above. Add `*.yourcompany.com` and route per-tenant
requests to the right service.
::

::
