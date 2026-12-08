---
title: "Letta Agent SDK enables stateful agents with persistent memory"
slug: "letta-agent-sdk-enables-stateful-agents-with-persistent-memory"
description: "The Letta Agent SDK is now available for building stateful agents that maintain identity and long-term memory across conversations, models, and different computer environments."
date: 2026-12-08T12:11:16+05:30
tags: [Letta, AIagents, SDK, StatefulAgents, Memory]
categories: ["AI", "AI Agents", "Developer Tools", "Artificial Intelligence", "Software Engineering"]
image: "https://avatars.githubusercontent.com/u/177780362?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Letta Agent SDK enables stateful agents with persistent memory

The Letta Agent SDK is now available for building stateful agents that maintain identity and long-term memory across conversations, models, and different computer environments.

## 🧩 Core Capabilities

The SDK allows developers to create an agent once and resume it from anywhere. Key features include:

- **Persistent Identity & Memory**: Each agent maintains its own identity and long-term memory, which are retained across conversations, model changes, and different computing environments.
- **Session Management**: Developers can resume sessions using `client.resumeSession(agentId)`. Sessions with environment overrides or memory confinement retain dedicated processes and must be closed separately.
- **Client Lifecycle**: Local and remote management clients can use `await using client = new LettaAgentClient(...)` or explicitly call `await client.close()`. Closing a client disposes its pooled management connection and shared local App Server. Local calls share one lazily started server per client; closing one session does not stop its siblings. Externally hosted servers are never stopped by the client.

## ⚙️ Developer Experience & Performance

The SDK is available via npm with `npm install @letta-ai/letta-agent-sdk`. It supports specific patterns for latency-sensitive applications:

- **Pre-initialization**: The runtime and transport can be initialized before the first user action without fetching transcript history or invoking the model. This is done by calling `await session.ready()` after `resumeSession`. `ready()` is idempotent and safe to call concurrently.
- **Measurement**: `SDKResultMessage.durationMs` measures the tracked turn but excludes session initialization. Developers should measure `ready()` separately when startup latency matters.
- **Error Handling**: A turn can recover from failed API runs. Run-scoped errors and explicitly nonterminal error notices remain as `stream_event` diagnostics while the harness continues. The final `result.success` determines whether a turn succeeded.
- **Concurrent Calls**: Top-level convenience functions own short-lived clients. To share a server across repeated or concurrent calls, use a `LettaAgentClient` instance.

## 💡 Quick Queries & Conversations

For simple questions that should not create or use a stateful agent, the SDK provides a `query()` function:

- `query()` creates an ordinary conversation from a supplied model and system prompt, streams the turn, and closes the runtime when iteration ends.
- It supports API-backed App Servers and local App Servers that advertise local conversation support. Older local App Servers return an upgrade error.
- To continue a conversation, pass the returned `query.conversationId` as `options.conversationId` on a later `query()` call. On resume, settings like `model` and `system` are ignored; the conversation keeps its stored configuration.
- Cloud queries require an explicit connected computer, while local and remote clients run conversations through their App Server.

#Letta #AIagents #SDK #StatefulAgents #Memory

---

*Source: [letta-ai/letta-agent-sdk](https://github.com/letta-ai/letta-agent-sdk)*
