---
title: Deployment
description: Continuous deployment from GitHub to Acme Cloud
---

# Deployment

Most teams deploy from GitHub — every push to `main` triggers a build, every
pull request gets a preview URL.

## Connect your repo

In **Dashboard → Projects → New**, click **Import from GitHub** and pick the
repo. Acme will request read access to that single repo (no broad OAuth
scope).

:::callout{type="tip"}
Use the [Acme GitHub App](https://github.com/apps/acme-cloud), not OAuth — it
gives fine-grained per-repo permissions.
:::

## Build configuration

Acme reads `acme.config.ts` at the repo root:

```ts
import { defineConfig } from '@acme/config'

export default defineConfig({
  build: {
    command: 'pnpm build',
    output: 'dist',
  },
  routes: [
    { path: '/api/*', handler: 'api' },
    { path: '/*', handler: 'web' },
  ],
})
```

## Preview deploys

Every PR gets a unique URL like `pr-42.your-project.acme.dev`. Comments are
posted on the PR with the link and a build summary.

## Production deploys

Merging to `main` (configurable) triggers a production deploy. The CLI shows
progress in real time:

```bash
acme logs --follow --env prod
```

## Rollback

If something goes wrong:

```bash
acme rollback
```

This atomically swaps in the previous bundle on every PoP.
