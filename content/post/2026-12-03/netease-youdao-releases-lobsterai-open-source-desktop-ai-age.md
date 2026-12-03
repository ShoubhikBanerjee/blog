---
title: "NetEase Youdao Releases LobsterAI Open-Source Desktop AI Agent"
slug: "netease-youdao-releases-lobsterai-open-source-desktop-ai-agent"
description: "NetEase Youdao has introduced LobsterAI, the first open-source desktop-grade AI agent from a major Chinese tech company. Powered by a bundled DeepSeek Harness (DSH) runtime, LobsterAI is a..."
date: 2026-12-03T18:10:09+05:30
tags: [LobsterAI, AIAgents, DeepSeek, NetEase, OpenSource]
categories: ["AI", "Artificial Intelligence", "AI Agents", "Open Source"]
image: "https://avatars.githubusercontent.com/u/3909232?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# NetEase Youdao Releases LobsterAI Open-Source Desktop AI Agent

NetEase Youdao has introduced LobsterAI, the first open-source desktop-grade AI agent from a major Chinese tech company. Powered by a bundled DeepSeek Harness (DSH) runtime, LobsterAI is a local-first application designed to read files, run tools, drive a browser, and edit Office documents to complete tasks on a user's computer or from their phone.

## 🧩 How it works

LobsterAI accepts task descriptions in plain language and is built to complete jobs rather than just provide answers. It interacts with the local environment and external tools using several capabilities:

* **Desktop Automation**: Performs GUI automation to operate native apps on Windows x64 and macOS 13 or later.
* **In-App Browser**: Features a browser the agent can drive, complete with tabs, saved logins, passkey (WebAuthn) support, visual annotations, and web search.
* **Document and File Editing**: Provides native in-app editing and side-panel previews for Word (.docx), Excel (.xlsx), and PowerPoint (.pptx) files, alongside support for images, video, PDFs, and HTML.
* **Chat Integration**: Integrates with WeChat, WeCom, Feishu/Lark, DingTalk, QQ, Telegram, and Discord, allowing users to send tasks from their phone.
* **Scheduled Tasks**: Employs a built-in SQLite scheduler to turn prompts into recurring jobs like morning briefs, weekly reports, and project health checks.

## ⚙️ Key details

The system is highly extensible and designed with safety constraints:

| Feature | Specification |
| --- | --- |
| **Licensing & Telemetry** | MIT-licensed, utilizing local storage with upstream telemetry disabled. |
| **Permission Presets** | Read-only, workspace-write, or full access with interactive approvals. |
| **Extensibility** | Supports Kits, Skills, OAuth MCP servers, and DeepSeek Harness ecosystem plugins. |
| **Multi-Agent Capabilities** | Create agents with independent personas, models, skills, and working directories. |

## 🚀 Availability

LobsterAI is open-source and run locally. Users can sign in to use built-in models, bring their own API keys, or install role-based kits configured for tasks in engineering, design, finance, and sales.

#LobsterAI #AIAgents #DeepSeek #NetEase #OpenSource

---

*Source: [netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)*
