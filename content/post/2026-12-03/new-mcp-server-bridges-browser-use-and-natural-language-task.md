---
title: "New MCP Server Bridges Browser-Use and Natural Language Tasks"
slug: "new-mcp-server-bridges-browser-use-and-natural-language-tasks"
description: "A new Model Context Protocol (MCP) server has been introduced to expose browser automation capabilities through the maintained public API of the browser-use library. This development allows..."
date: 2026-12-03T18:10:09+05:30
tags: [BrowserUse, MCP, BrowserAutomation, Python, AITools]
categories: ["AI", "AI Agents", "Developer Tools", "Web Automation", "Model Context Protocol"]
image: "https://avatars.githubusercontent.com/u/1959182?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New MCP Server Bridges Browser-Use and Natural Language Tasks

A new Model Context Protocol (MCP) server has been introduced to expose browser automation capabilities through the maintained public API of the browser-use library. This development allows developers to integrate isolated browser sessions into their AI workflows using a single tool designed for natural-language task execution.

## 🧩 How It Works

The server provides one primary tool, `run_browser_agent`, which executes a natural-language browser task within a fresh, isolated browser session. Each request owns its browser session and the system always attempts cleanup upon completion. 

To ensure stability when upstream internals change, the server deliberately avoids subclassing browser-use's private agent, telemetry, prompt, or message-manager internals. Instead, provider adapters are sourced directly from browser-use, which keeps the MCP boundary stable.

## ⚙️ Key Details

- **Environment Requirements**: Python 3.11.5 or newer is required, supporting the 3.11 through 3.14 series. The default browser is Chrome/Chromium, unless an external connection is made via the `BROWSER_USE_CDP_URL` environment variable.
- **Provider Support**: The system requires an API key for selected hosted model providers. Supported provider values include `anthropic`, `azure_openai`, `browser_use`, `deepseek`, `gemini`, `ollama`, and `openai`. Ollama is the sole keyless option.
- **Input Validation**: The server validates tool input before allocating a model or browser session. It rejects empty tasks, limits both the task and optional context to 20,000 characters each, and bounds `MCP_MAX_STEPS` to 1–100 and `MCP_MAX_ACTIONS_PER_STEP` to 1–20.
- **Concurrency and Timeout**: Each run is cut off after `MCP_RUN_TIMEOUT_SECONDS` (default 600 seconds). By default, only one run holds a browser at once (`MCP_MAX_CONCURRENT_RUNS` defaults to 1); later requests wait for a free slot. The run slot remains occupied while cleanup attempts finish.
- **Cleanup Mechanisms**: Cleanup is shielded from request cancellation with separate graceful-stop and forced-stop deadlines. The original cancellation is preserved, and failed shutdown attempts are logged.

## 🚀 Availability and Deployment

The production container includes Chromium and runs the MCP process as UID 10001, defaulting to headless browsing. The console command starts FastMCP over stdio. Users must configure the server as a child process of their MCP client; it should not be started separately and pointed to via a TCP port. The server does not load `.env` files itself. 

An included `smithery.yaml` uses the same frozen command and provider contract. Smithery does not assume a CDP port; an explicit authenticated CDP URL must be provided only when attaching to an existing browser is intentional. CI is configured to run functional gates on Python 3.11 through 3.14, reproduce the owned artifact, and build both Docker targets. The runtime container must pass probes as UID 10001 with networking disabled, and a separate required job exports the exact runtime graph and runs an unsuppressed pip-audit.

#BrowserUse #MCP #BrowserAutomation #Python #AITools

---

*Source: [JovaniPink/mcp-browser-use](https://github.com/JovaniPink/mcp-browser-use)*
