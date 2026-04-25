---
title: Cards & Steps
description: Linkable cards, card groups, and numbered step flows
---

# Cards, CardGroups, Steps

## Cards

A `card` is a clickable callout block. Pair with `cardGroup` for a grid.

::card{title="Standalone card" href="/guides/quickstart" icon="zap"}
A single card links to one place. Inside, you can use **markdown**.
::

## CardGroup

::cardGroup{cols="3"}

::card{title="One" href="/guides/quickstart"}
Step into your first deploy.
::

::card{title="Two" href="/guides/configuration"}
Configure environments.
::

::card{title="Three" href="/guides/deployment"}
Set up CI.
::

::

## Steps

`steps` produces a numbered, vertical flow that's easier to follow than a plain
ordered list.

:::steps

::step{title="Install the CLI"}
Run `npm i -g @acme/cli` and verify with `acme --version`.
::

::step{title="Authenticate"}
`acme login` opens your browser to grant the CLI an API token.
::

::step{title="Deploy"}
`acme deploy` ships your service to every PoP.
::

:::

## Syntax

```md
::cardGroup{cols="2"}

::card{title="Title" href="/path" icon="rocket"}
Body markdown
::

::card{title="Another"}
Card without a link.
::

::

:::steps
::step{title="First"}
Body
::
::step{title="Second"}
Body
::
:::
```
