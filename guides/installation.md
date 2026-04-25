---
title: Installation
description: Install the Acme CLI on your platform
---

# Installation

The Acme CLI is the primary way to interact with Acme Cloud. Pick your
platform below.

## macOS

```bash
brew install acme/tap/cli
```

## Linux

```bash
curl -fsSL https://acme.example.com/install.sh | sh
```

## Windows

Use [Scoop](https://scoop.sh):

```powershell
scoop bucket add acme https://github.com/acme/scoop-bucket
scoop install acme
```

## Verifying the install

```bash
acme --version
# acme/2.4.1 (darwin/arm64)
```

:::callout{type="warning"}
The CLI auto-updates by default. Disable with `acme config set autoupdate false`
if you need version pinning.
:::

## Uninstall

| Platform | Command                   |
| -------- | ------------------------- |
| macOS    | `brew uninstall acme`     |
| Linux    | `rm $(which acme)`        |
| Windows  | `scoop uninstall acme`    |
