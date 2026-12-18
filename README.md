# Chainage for AI assistants

[Chainage](https://chainage.fluidzero.ai) is quality assurance for road construction: inspections (RFIs) by chainage, layer and side, tests, approvals and progress. This repository is the Claude Code plugin for it.

## Install in Claude Code

```bash
claude plugin marketplace add fluidzero/chainage
```

```bash
claude plugin install chainage@fluidzero
```

Then sign in with your Chainage account: run `/mcp` in Claude Code and choose **chainage** (or `claude mcp login plugin:chainage:chainage`). After that, ask in plain words:

- "What needs my approval today?"
- "Show progress on the GSB layer"
- "Raise an inspection for 12+350 to 12+500 LHS"

The plugin adds two things: the hosted Chainage MCP server (`https://mcp.chainage.fluidzero.ai/mcp`) and a skill that teaches Claude how Chainage works. You need a Chainage account; what you can see and change is exactly what your account can in the app. Your organisation's administrator decides whether assistants may read only or also make changes, and every change is previewed before it is applied.

## Other assistants

```bash
npx @fluidzero/chainage setup
```

sets up Codex, Cursor, VS Code, Gemini CLI, OpenCode and others, and prints the steps for Claude.ai and ChatGPT.

## Remove

```bash
claude plugin uninstall chainage@fluidzero
```

Copyright Escape Velocity Labs Inc. All rights reserved.
