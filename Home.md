# devin-bridge

Policy-gated bridge that drives `devin.exe acp` from the outside: create/resume isolated Devin sessions per project, send prompts, stream results — with a `policy.json` deciding what the session may do.

## Why it exists

CI and external tooling need to talk to Devin programmatically. Bridge wraps ACP in an explicit policy layer so automation can never exceed its mandate. Node.js; CI matrix on Node 22 + 24.

## Install

```bash
npm install
devin-bridge --help
```

Requires Python 3.10+ unless noted. Linux, Personal Windows and Corporate Windows are supported; see the repo's platform READMEs for differences.

## Core commands

| Command | What it does |
|---|---|
| `devin-bridge` | policy-gated ACP session driver |

## What it touches

**Reads:** `policy.json`, ACP stream.
**Writes:** whatever the policy permits — gates are deny-by-default.

## Limitations

- Windows-only in practice (it drives `devin.exe`).
- Policy is the product: review `policy.json` before running.

---
*Unofficial community project. Not affiliated with Cognition AI. Part of the [devin-* ecosystem](https://github.com/Icaro0310/awesome-devin).*
