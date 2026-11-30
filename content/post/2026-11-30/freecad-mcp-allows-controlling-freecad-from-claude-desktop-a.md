---
title: "FreeCAD MCP allows controlling FreeCAD from Claude Desktop and other clients"
slug: "freecad-mcp-allows-controlling-freecad-from-claude-desktop-and-other-clients"
description: "A new integration, FreeCAD MCP, allows users to control FreeCAD directly from Claude Desktop and other MCP clients. This setup enables the creation and editing of models, execution of Python scripts,..."
date: 2026-11-30T18:09:48+05:30
tags: [FreeCAD, MCP, ClaudeDesktop, AI, CAD]
categories: ["AI", "AI Agents", "Computer-Aided Design", "Developer Tools"]
image: "https://avatars.githubusercontent.com/u/991515?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# FreeCAD MCP allows controlling FreeCAD from Claude Desktop and other clients

A new integration, FreeCAD MCP, allows users to control FreeCAD directly from Claude Desktop and other MCP clients. This setup enables the creation and editing of models, execution of Python scripts, document inspection, and running Finite Element Method (FEM) analyses.

## 🧩 How it works

FreeCAD MCP consists of two primary components:
- **Addon**: Runs inside FreeCAD.
- **MCP Server**: Launched by your client.

Connections between these components use `localhost` by default. The system supports opt-in typed CAD operations, document scope, and disabled Python tools in restricted mode.

## ⚙️ Installation and Setup

To use FreeCAD MCP, you need FreeCAD and either `uv` or `uvx`. The setup process involves:
- Cloning the repository: `git clone https://github.com/neka-nat/freecad-mcp.git`
- Copying the `addon/FreeCADMCP` directory into your FreeCAD addon directory.
- Restarting FreeCAD.
- Selecting the **MCP Addon** workbench and clicking **Start RPC Server** in the **FreeCAD MCP** toolbar.
- Adding the configuration entry to `claude_desktop_config.json`.
- Restarting Claude Desktop to load the configuration while keeping FreeCAD open with its RPC server running.

## 💡 Capabilities and Documentation

The integration supports various workflows, including:
- **Tools**: Access to available tools, screenshots, and FEM analysis.
- **Code Execution**: GUI execution, background jobs, headless scripts, and timeout troubleshooting.
- **Demos and Examples**: Design demos, FEM examples, and integrations with ADK and LangChain.
- **Docker**: Support for running the MCP server in a container with client setup and networking.

#FreeCAD #MCP #ClaudeDesktop #AI #CAD

---

*Source: [neka-nat/freecad-mcp](https://github.com/neka-nat/freecad-mcp)*
