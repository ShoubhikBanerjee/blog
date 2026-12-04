---
title: "codex-acp: stdio Agent Server for Codex App Server Integration"
slug: "codex-acp-stdio-agent-server-for-codex-app-server-integration"
description: "codex-acp is a stdio ACP agent server that starts the Codex App Server, translates ACP requests into Codex operations, and maps Codex events back to the client. It supports multiple authentication..."
date: 2026-12-04T06:10:02+05:30
tags: [codexacp, ACP, AIAgents, stdio, MCP]
categories: ["AI", "AI Agents", "Developer Tools", "Large Language Models", "Software Architecture"]
image: "https://avatars.githubusercontent.com/u/235308037?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# codex-acp: stdio Agent Server for Codex App Server Integration

codex-acp is a stdio ACP agent server that starts the Codex App Server, translates ACP requests into Codex operations, and maps Codex events back to the client. It supports multiple authentication methods, extensive session management, and various extensions for advanced agent workflows.

## 🔍 Overview
codex-acp acts as an intermediary between ACP clients and the Codex system. It handles the lifecycle of Codex sessions and manages the translation of protocols, ensuring that client requests are executed as Codex operations and resulting events are returned in a standardized format.

## 🧩 How it works
The server supports a variety of authentication and configuration methods:
- **Authentication**: Supports ChatGPT login, API key authentication (via `CODEX_API_KEY` or `OPENAI_API_KEY`), and client-provided custom gateway authentication. The environment variable `CODEX_API_KEY` takes precedence over `OPENAI_API_KEY`. ChatGPT login can be hidden in browserless environments by setting `NO_BROWSER=1`.
- **Model and Session Configuration**: Users can preview and select the model, reasoning effort, fast mode, approval settings, sandbox mode, and configured Codex permission profiles through session options.
- **Input and Output**: Accepts text prompts, embedded context, images, resource links, and additional workspace directories. Emits events for shell commands, file changes, permission requests, MCP tool calls, terminal output, reasoning, plans, web search, image generation, image views, token usage, and reviews.
- **Extensions**: Features compact file changes via the AIR diff patch extension, specific tool call contracts for AIR, and session-scoped long-running goals. It includes native ACP subagent sessions with separate child histories and permissions, session cursors for forking, in-place message editing, and mid-turn steering.
- **Async and Background Tasks**: Supports async Codex questions as non-blocking form elicitations and background terminal tasks with standard ACP v2 state. It provides read-only session history replay without acquiring the Codex writer lock.
- **MCP Support**: Integrates client-provided MCP servers over stdio, HTTP, or the existing ACP connection.

## ⚙️ Key details
The tool includes a suite of slash commands and environment variables for configuration:

| Feature/Command | Description |
| :--- | :--- |
| `/status`, `/mcp`, `/skills`, `/goal`, `/review`, `/compact`, `/logout` | Slash commands for managing session state and actions. `/mcp` supports a `reconnect` subcommand. |
| `INITIAL_AGENT_MODE` | Environment variable to set the initial mode: `read-only`, `workspace-write`, `agent`, `agent-full-access`, or `permission-profile:<profile-id>`. |
| `CODEX_PATH` | Specifies an alternative Codex binary for the adapter to run. |

The npm package includes a compatible `@openai/codex` dependency. Clients can query authentication status before starting a session. For AIR (Agent Interaction Requirements), it supports a per-turn agent file-change report and typed warnings/errors through the session failure extension.

## 🚀 Availability
codex-acp is distributed as an npm package. The standard channel provides released versions, while the `preview` channel allows users to try changes that have landed on `main` but are not yet released. Pushes to `main` trigger preview publishing without waiting for CI or release-please processes, and release commits are excluded from preview updates.

#codex-acp #ACP #AIAgents #stdio #MCP

---

*Source: [agentclientprotocol/codex-acp](https://github.com/agentclientprotocol/codex-acp)*
