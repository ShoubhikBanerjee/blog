---
title: "Spring AI A2A Exposes ChatClient Agents via Protocol"
slug: "spring-ai-a2a-exposes-chatclient-agents-via-protocol"
description: "Spring AI A2A has been released, providing server-side support for exposing Spring AI ChatClient-based agents via the Agent-to-Agent (A2A) protocol. This project allows developers to add a dependency..."
date: 2026-12-22T22:07:06+05:30
tags: [SpringAI, A2AProtocol, JavaDevelopment, AIagents, Microservices]
categories: ["AI", "AI Agents", "Software Development", "Backend Engineering", "Interoperability"]
image: "https://avatars.githubusercontent.com/u/190035333?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Spring AI A2A Exposes ChatClient Agents via Protocol

Spring AI A2A has been released, providing server-side support for exposing Spring AI ChatClient-based agents via the Agent-to-Agent (A2A) protocol. This project allows developers to add a dependency and provide specific beans to automatically expose their agents.

## 🧩 How it works
The framework bridges A2A and Spring AI's ChatClient using a `DefaultAgentExecutor`. The system handles endpoints, task lifecycle, JSON-RPC, and error handling automatically. The request flow follows this path:
- `MessageController` receives the JSON-RPC request.
- The A2A SDK `RequestHandler` creates a task.
- `DefaultAgentExecutor` invokes the `ChatClientExecutorHandler`.
- The `ChatClient` calls the LLM and executes tools.
- The response is wrapped as a task artifact and returned to the client.

## ⚙️ Key details
Developers must provide three specific beans to integrate the system:
- `ChatClient`
- `AgentCard`
- `AgentExecutor`

The key features of the project include:
- A2A Protocol Server
- Spring AI ChatClient Integration
- Full `@Tool` Support
- Auto-Configuration

The endpoints available on the local server are defined as follows:

| Endpoint | Controller | Function |
| :--- | :--- | :--- |
| `POST /` | `MessageController` | `sendMessage` |
| `GET /card` | `AgentCardController` | Discovery |
| `GET /tasks/{id}` | `TaskController` | Status |

## 💡 Why it matters
This implementation separates the core agent framework from the A2A integration. The project specifically exposes Spring AI's `ChatClient` as an A2A server. For A2A built into an agent framework natively, the evidence points to Spring AI Agent, which provides native integration to the A2A client and server.

#SpringAI #A2AProtocol #JavaDevelopment #AIagents #Microservices

---

*Source: [spring-ai-community/spring-ai-a2a](https://github.com/spring-ai-community/spring-ai-a2a)*
