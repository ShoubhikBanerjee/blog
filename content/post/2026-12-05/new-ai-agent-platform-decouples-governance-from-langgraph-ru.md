---
title: "New AI Agent platform decouples governance from LangGraph runtime for production"
slug: "new-ai-agent-platform-decouples-governance-from-langgraph-runtime-for-production"
description: "A new AI Agent platform base has been introduced to address the difficulties of moving agent development from demo to enterprise production. The system is built on the LangGraph ecosystem and focuses..."
date: 2026-12-05T18:06:40+05:30
tags: [AIAgents, LangGraph, DevOps, EnterpriseAI, MCP, BackendArchitecture]
categories: ["AI", "AI Agents", "Software Engineering", "Platform Architecture", "Observability"]
image: "https://avatars.githubusercontent.com/u/49424737?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New AI Agent platform decouples governance from LangGraph runtime for production

A new AI Agent platform base has been introduced to address the difficulties of moving agent development from demo to enterprise production. The system is built on the LangGraph ecosystem and focuses on decoupling platform governance from agent execution to resolve issues like permission gaps, state loss, and model switching difficulties common in monolithic 'big ball of mud' architectures.

## 🧩 How it works

The architecture separates concerns into distinct layers communicating via a 60-second managed short-term delegation credential (Delegation JWT):

*   **Platform Control Plane:** Handles authentication, multi-tenant/project isolation, audit logging, and model catalog governance.
*   **Agent Execution Plane:** Dedicated to graph orchestration, tool assembly, and state machine operation.
*   **Communication:** The two layers use Delegation JWTs to communicate without contaminating each other's contexts.

## ⚙️ Key details

The platform is designed around `LangGraph` and `LangChain` ecosystems, incorporating engineering ideas from `open-swe`, `deepagents`, and `deer-flow`. It includes several specific technical components:

| Component | Function |
| :--- | :--- |
| **Platform API** | Core control plane for auth, two-layer RBAC, project isolation, audit logs, model catalog governance, PII masking, and AI gateway budget control. |
| **Platform Web** | Industrial-grade management console featuring workspace dashboards, streaming dialogue, immersive sandbox, Canvas graph workshop, and diagnostic center. |
| **Runtime Service** | Agent execution engine for LangGraph registration, tool/MCP assembly, session scheduling, and six 'anti-explosion' middleware. |
| **Eval Runner** | Independent evaluation engine using DeepEval gateway, multi-round simulation, and white-box forensics. |
| **Knowledge Studio** | Native knowledge hub based on LightRAG architecture, offering a Canvas 2.0 force-directed graph workshop and read-only retrieval MCP. |
| **Observability Center** | Full-chain observability using W3C `traceparent`, MLflow/EvalFlow tracking, and Loki millisecond-level log alignment. |

## 🛡️ Stability and Security Features

To ensure stable operation of complex long-running tasks, the platform includes:

*   **Context Protection:** Spill-to-Disk overflow and virtual folding mechanisms.
*   **Resource Management:** Token budget soft-stopping and marginal convergence brakes for research tasks.
*   **Fault Tolerance:** Elastic MCP fault-tolerant loading.
*   **Sandboxing:** Pure Docker sandbox with streaming direct output compression.
*   **Security:** One-way Scoped HMAC authentication for the Knowledge Studio, requiring no reverse penetration tunnels.

## 🚀 Availability

The platform reserves clear extension points for custom Agent graphs, custom Tools, standard MCP services, and Skills. It is designed for other enterprises to pull as a template for rapidly assembling their own vertical business Agents. The frontend is built as a Vue 3 single-page application, supporting compact workspace dashboards, dialogue flows, and millisecond-level troubleshooting drawers.

#AIAgents #LangGraph #DevOps #EnterpriseAI #MCP #BackendArchitecture

---

*Source: [ljxpython/ai-agent-platform](https://github.com/ljxpython/ai-agent-platform)*
