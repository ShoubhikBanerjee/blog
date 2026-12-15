---
title: "Ailoy warns of unaffiliated token amid agent SDK launch"
slug: "ailoy-warns-of-unaffiliated-token-amid-agent-sdk-launch"
description: "Ailoy has clarified that neither Ailoy nor Brekkylab have launched any token. The organization stated that the 'AILOY' token currently on Base is not affiliated with them and uses their name and..."
date: 2026-12-15T18:07:40+05:30
tags: [Ailoy, OpenSource, AIAgents, Rust, Python, NodeJS]
categories: ["AI", "AI Agents", "Software Development", "Open Source", "Virtualization"]
image: "https://avatars.githubusercontent.com/u/130592615?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Ailoy warns of unaffiliated token amid agent SDK launch

Ailoy has clarified that neither Ailoy nor Brekkylab have launched any token. The organization stated that the "AILOY" token currently on Base is not affiliated with them and uses their name and links without permission. Ailoy emphasized that it will never ask users to buy a token.

## 🧩 Core Functionality

Ailoy is an open-source, model-agnostic agent SDK designed for Python, Node.js, and Rust, with a built-in sandbox. The SDK supports a unified API across these languages, derived from a single Rust core, ensuring the same builder and run loop are available in all three environments.

The sandbox is integrated into the agent construction process rather than acting as a separate service. Each agent operates within its own Linux microVM managed by virtx, which allows the agent to:

*   Install software
*   Write and run code
*   Utilize the GPU
*   Maintain files without impacting the host machine

## ⚙️ Technical Specifications

The SDK is compatible with Linux, Windows, and macOS. The Python and Node.js packages require no system dependencies. The architecture does not rely on Docker, background daemons, or sandbox accounts.

GPU access is provided through Vulkan, allowing the microVM to use the host's graphics processing capabilities. The system includes an agent loop, shell and file tools, MCP support, skills, and memory features.

| Component | Detail |
| :--- | :--- |
| Languages | Python, JavaScript (TypeScript), Rust |
| Operating Systems | Linux, Windows, macOS |
| Virtualization | Linux microVM via virtx |
| GPU Access | Vulkan host passthrough |
| Dependencies | No system dependencies for Python/Node.js packages |

## 🚀 Model Integration

Model configuration in Ailoy is defined by a single string identifier. Supported models include:

*   `anthropic/claude-haiku-5-5`
*   `openai/gpt-6-luna`
*   `google/gemini-3.1-pro`
*   `deepseek-ai/deepseek-chat`
*   Models hosted on a user's own server

Authentication methods vary by provider:

*   **Claude and GPT:** Routed through logged-in Claude Code or Codex by default, meaning no API key is required for personal use on existing plans.
*   **Gemini:** Routed through Gemini CLI, which requires Google sign-in with a Gemini Code Assist license. Users with a Gemini API key must switch the `google` identifier to the `api` backend.
*   **Commercial Use:** For products intended for other users, an API key is required, in compliance with Anthropic's terms.

## 💡 Current Status

Ailoy is under active development, and its API is subject to change between versions. Ailoy 0.3 is a distinct library from version 0.2. Code utilizing `ailoy-node` or `ailoy-web`, or running models internally within Ailoy, is specific to version 0.2.

#Ailoy #OpenSource #AIAgents #Rust #Python #NodeJS

---

*Source: [brekkylab/ailoy](https://github.com/brekkylab/ailoy)*
