---
title: "Crust Launches as a Local Security Gateway for AI Agents"
slug: "crust-launches-as-a-local-security-gateway-for-ai-agents"
description: "Crust is a transparent, local gateway positioned between AI agents and LLM providers. It functions as a security layer that intercepts tool calls and blocks dangerous actions before they execute,..."
date: 2026-12-15T22:12:05+05:30
tags: [AISecurity, LocalAI, LLM, DevTools, MCP]
categories: ["AI", "AI Security", "LLM Infrastructure", "Developer Tools", "Privacy"]
image: "https://avatars.githubusercontent.com/u/258549140?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Crust Launches as a Local Security Gateway for AI Agents

Crust is a transparent, local gateway positioned between AI agents and LLM providers. It functions as a security layer that intercepts tool calls and blocks dangerous actions before they execute, ensuring that user data remains on the local machine without requiring any code changes to existing applications.

## 🔍 Overview

Crust operates as a reverse proxy for Streamable HTTP MCP servers, utilizing the same rule engine without requiring stdio. It is designed to inspect both MCP and ACP methods simultaneously, which is useful when the protocol spoken by a subprocess is unknown. The tool sits directly between the agent and the LLM API to monitor traffic in real-time.

## 🧩 How it works

The system scans tool calls in both the request (conversation history) and the response (new actions) before execution takes place. This process covers various types of interactions, including file reads, shell commands, and network requests.

## ⚙️ Key details

*   **Evaluation Pipeline:** Handles input sanitization, Unicode normalization, obfuscation detection, secret scanning, path resolution, and rule matching.
*   **Host Application:** Configures self-protection and plugin callbacks.
*   **Logging:** All activity is logged locally to encrypted storage.
*   **Auto Mode:** This is the default setting. It detects the LLM provider from the model name with zero configuration.
*   **Authentication:** The agent's existing auth is passed through the system.

#AISecurity #LocalAI #LLM #DevTools #MCP

---

*Source: [BakeLens/crust](https://github.com/BakeLens/crust)*
