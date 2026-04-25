---
title: Quickstart
description: Get a service running on Acme Cloud in five minutes
---

# Quickstart

You'll deploy a small "Hello, world" service, route traffic to it, and verify
it's live — without leaving the terminal.

:::callout{type="info"}
This guide assumes you have an Acme account. If not, [sign up first](https://acme.example.com/signup).
:::

## Prerequisites

- Node.js 20 or newer
- The Acme CLI: `npm i -g @acme/cli`
- An API key from your dashboard

## Steps

:::steps

::step{title="Initialize a project"}
Create a new directory and scaffold a service:

```bash
mkdir hello-acme && cd hello-acme
acme init --template hello-world
```
::

::step{title="Authenticate"}
Pass your API key to the CLI. You can get one from
**Dashboard → Settings → API keys**.

```bash
acme login
```
::

::step{title="Deploy"}
The first deploy creates a project, a default route, and an HTTPS endpoint.

```bash
acme deploy
```

You should see output like:

```
✓ Built bundle (12.4 KB)
✓ Uploaded to edge
✓ Live at https://hello-acme.acme.dev
```
::

::step{title="Verify"}
Curl your endpoint to confirm it's responding:

```bash
curl https://hello-acme.acme.dev
# Hello, world!
```
::

:::

## What just happened

When you ran `acme deploy`, the CLI:

1. Bundled your service for the edge runtime.
2. Pushed the bundle to Acme's global object store.
3. Activated the bundle on every PoP simultaneously.

## Next up

::cardGroup{cols="2"}

::card{title="Add a custom domain" href="/guides/configuration"}
Point `docs.yourcompany.com` at your service.
::

::card{title="Set up CI/CD" href="/guides/deployment"}
Automate deploys from GitHub.
::

::
