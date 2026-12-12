---
title: "DemoGPT Launches AgentHub and nightskill for LLM Agent Development"
slug: "demogpt-launches-agenthub-and-nightskill-for-llm-agent-development"
description: "DemoGPT, a library for creating and customizing AI agents, has introduced new capabilities including nightskill, a tool that enables agents to learn software usage. These additions aim to consolidate..."
date: 2026-12-12T18:07:32+05:30
tags: [AIagents, DemoGPT, LLM, OpenSource, MCP]
categories: ["AI", "AI Agents", "Software Development", "Open Source"]
image: "https://avatars.githubusercontent.com/u/34304254?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# DemoGPT Launches AgentHub and nightskill for LLM Agent Development

DemoGPT, a library for creating and customizing AI agents, has introduced new capabilities including nightskill, a tool that enables agents to learn software usage. These additions aim to consolidate tools, prompts, frameworks, and models required for building Large Language Model (LLM) agents in a single ecosystem.

## 🧩 How it Works

- **Agent Creation**: Developers can create, customize, and use AI agents equipped with various tools.
- **Custom Tools**: Custom tools can be instantiated and added to an agent, which then processes inputs using the specified Large Language Model (LLM).
- **Software Learning**: The **nightskill** component allows agents to learn any app overnight by running them in a sandbox environment.

## ⚙️ Key Details

When targeting desktop or web applications, nightskill performs the following functions:

- Explores the designated desktop app (Linux, Windows, macOS) or web app in a sandbox.
- Remembers successful interactions.
- Generates verified Agent Skills.
- Creates an MCP server compatible with Claude Code, Codex, Gemini CLI, or any other MCP client.

To use the DemoGPT AgentHub library, users install the main package via pip:

```bash
pip install demogpt
```

Creating and utilizing a custom tool involves the following steps:

1. Instantiate the custom tool object.
2. Create a `ToolCallingAgent` instance, passing the custom tool and an LLM instance.
3. Run the agent with a prompt specifying the use of the custom tool.

## 🚀 Availability

- The tool is open source.
- It can be executed using the command `docker compose up`.

#AIagents #DemoGPT #LLM #OpenSource #MCP

---

*Source: [melih-unsal/DemoGPT](https://github.com/melih-unsal/DemoGPT)*
