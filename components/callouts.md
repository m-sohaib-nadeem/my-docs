---
title: Callouts
description: Highlight notes, tips, warnings, and dangers
---

# Callouts

Use callouts to draw attention to information that doesn't fit the prose flow —
notes, tips, warnings, dangers.

## Variants

:::callout{type="note"}
**Note** — neutral context the reader should know.
:::

:::callout{type="info"}
**Info** — background information; same visual as note.
:::

:::callout{type="tip"}
**Tip** — a shortcut or best practice.
:::

:::callout{type="success"}
**Success** — confirmation that something worked.
:::

:::callout{type="warning"}
**Warning** — heads-up about something that could go wrong.
:::

:::callout{type="danger"}
**Danger** — destructive or security-critical actions.
:::

## With a title

:::callout{type="warning" title="Read this before deploying"}
The `--force` flag bypasses the staging gate. Use it only when you've already
validated the change in preview.
:::

## Syntax

```md
:::callout{type="tip" title="Optional title"}
Body content goes here. **Markdown** works inside.
:::
```

Valid `type` values: `note`, `info`, `tip`, `success`, `warning`, `danger`.
