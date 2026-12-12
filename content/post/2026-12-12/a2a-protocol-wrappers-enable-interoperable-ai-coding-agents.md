---
title: "A2A Protocol Wrappers Enable Interoperable AI Coding Agents"
slug: "a2a-protocol-wrappers-enable-interoperable-ai-coding-agents"
description: "A set of A2A protocol wrappers has been released, allowing AI backends to function as interoperable agents. These tools convert coding agents into spec-compliant A2A servers, enabling other agents to..."
date: 2026-12-12T22:07:44+05:30
tags: [AIAgents, A2AProtocol, DeveloperTools, Interoperability, CodingAgents]
categories: ["AI", "AI Agents", "Developer Tools", "Software Engineering", "Machine Learning"]
image: "https://avatars.githubusercontent.com/u/124822098?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# A2A Protocol Wrappers Enable Interoperable AI Coding Agents

A set of A2A protocol wrappers has been released, allowing AI backends to function as interoperable agents. These tools convert coding agents into spec-compliant A2A servers, enabling other agents to call them via a standardized endpoint.

## 🧩 How it works
The system allows users to run coding agents as servers that any other agent can call. Key operational details include:
- **Configuration:** Users can drop a JSON config to generate a server, or use one command per agent.
- **Endpoints:** A standard A2A endpoint is exposed, supporting an agent card at `/.well-known/agent-card.json` that defines the agent and connection methods.
- **Interactions:** Messages return a task with a state (working, completed, failed, canceled) and an artifact. Messages sharing the same `contextId` continue the same backend session.
- **Cancellation:** The `tasks/cancel` command stops the running turn rather than just marking the task status.
- **Tools:** Supports MCP servers from config files and other A2A agents as sub-agents/tools.
- **Modes:** Interaction modes include `auto` (backend policy), `ask` (permissions go to client), and `allow-all` (for containers/VMs).

## ⚙️ Key details
The wrappers support multiple AI backends and adhere to specific protocol standards:
- **Protocol Support:** A2A v1.0 and v0.3 on the same port, using JSON-RPC and REST, with streaming over SSE.
- **Core Library:** Built on the shared `@a2a-wrapper/core` and the official `@a2a-js/sdk`.
- **Telemetry:** Includes OpenTelemetry traces and token usage counts on every finished task, with cost reporting where the backend supports it.
- **Compatibility:** Written in TypeScript, requires Node.js >=20.0.0, and is available under the MIT license.

## 📦 Supported Agents
The evidence lists five specific wrappers, each driving a distinct coding agent:

| Wrapper | Drives Agent | Underlying SDK |
| :--- | :--- | :--- |
| a2a-copilot 3.0.0 | GitHub Copilot | @microsoft/copilot-sdk 2.0.8 |
| a2a-claude 1.1.0 | Claude | @anthropic-ai/claude-agent-sdk 0.3.337 |
| a2a-opencode 2.1.0 | OpenCode | @opencode-ai/sdk 1.19.6 |
| a2a-codex 2.1.0 | OpenAI Codex | @openai/codex-sdk 0.174.0 |
| a2a-antigravity 1.1.0 | Google Antigravity (Gemini) | google-antigravity 0.1.24 |

## 🚀 Availability and Testing
- **Releases:** Stable releases are available on npm, with canary tags for pending changes on main.
- **Platform Support:** `a2a-copilot` and `a2a-claude` run real tasks on Linux, macOS, and Windows, supporting Node.js 20, 22, and 24, as well as Docker containers.
- **CI Testing:** Continuous integration runs official A2A SDK clients for JavaScript (`@a2a-js/sdk`) and Python (`a2a-sdk`) against `a2a-copilot` and `a2a-claude`.
- **Build Status:** All five wrappers build and pass unit tests on Linux and start from their Docker images.

## 💡 Why it matters
The A2A layer distinguishes itself from MCP by connecting agents to each other, whereas MCP connects an agent to its tools. This architecture allows coding agents to operate within a broader ecosystem of interoperable AI agents.

#AIAgents #A2AProtocol #DeveloperTools #Interoperability #CodingAgents

---

*Source: [shashikanth-gs/a2a-wrapper](https://github.com/shashikanth-gs/a2a-wrapper)*
