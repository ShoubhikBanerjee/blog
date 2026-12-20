---
title: "New sequential thinking MCP server introduces multi-agent workflow for LLM clients"
slug: "new-sequential-thinking-mcp-server-introduces-multi-agent-workflow-for-llm-clients"
description: "A new sequential thinking process has been introduced using a Multi-Agent System (MAS) built with the Agno framework. This system functions as an MCP server designed to extend MCP-compatible LLM..."
date: 2026-12-20T18:07:06+05:30
tags: [MCP, Agno, LLM, MultiAgentSystem, AI]
categories: ["AI", "Artificial Intelligence", "Software Development", "Machine Learning"]
image: "https://avatars.githubusercontent.com/u/1439628?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New sequential thinking MCP server introduces multi-agent workflow for LLM clients

A new sequential thinking process has been introduced using a Multi-Agent System (MAS) built with the Agno framework. This system functions as an MCP server designed to extend MCP-compatible LLM clients, such as Claude Desktop, with structured sequential-thinking capabilities.

## 🧩 How it works

The server exposes a single tool, `sequentialthinking`, which executes a fixed multi-agent workflow. The process is deterministic and follows a full exploration strategy for every request:

* Initial Synthesis: The synthesis agent evaluates the request.
* Parallel Processing: Six specialist agents run simultaneously using `asyncio.gather`.
* Final Synthesis: The synthesis agent aggregates the output to answer the original question.

## ⚙️ Key details

The system utilizes two types of models to optimize performance:

| Model Role | Usage |
| :--- | :--- |
| Enhanced Model | Used by the synthesis agent for integration tasks |
| Standard Model | Used by the specialist agents |

Additional operational requirements include:

* Web Research: Every agent except the synthesis agent can use ExaTools for research if an `EXA_API_KEY` is provided.
* Iterative Execution: Users should treat the tool as a multi-step loop rather than a one-shot call.
* Reflection: The workflow supports revision steps; users should monitor `structuredContent.should_continue` and provide a revision step with `isRevision=true` if a response is weak or incorrect.

## 🚀 Availability

To implement this system, the following requirements must be met:

* Python 3.10+
* An LLM API key from a supported provider
* The uv package manager (recommended) or pip
* Optional: EXA_API_KEY for web research functionality

#MCP #Agno #LLM #MultiAgentSystem #AI

---

*Source: [FradSer/mcp-server-mas-sequential-thinking](https://github.com/FradSer/mcp-server-mas-sequential-thinking)*
