---
title: "Cross-Platform AI Desktop Cowork App Launches with Multi-Provider Support"
slug: "cross-platform-ai-desktop-cowork-app-launches-with-multi-provider-support"
description: "A new cross-platform AI desktop application has been released, positioning itself as a 'chat cowork' tool that integrates over 10 LLM providers, a RAG knowledge base, and MCP tools. The software is..."
date: 2026-12-23T22:07:08+05:30
tags: [Electron, React, Mastra, AIAgent, LocalLLM, MCP]
categories: ["AI", "AI Agents", "Developer Tools", "Large Language Models", "Productivity"]
image: "https://avatars.githubusercontent.com/u/13805682?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Cross-Platform AI Desktop Cowork App Launches with Multi-Provider Support

A new cross-platform AI desktop application has been released, positioning itself as a "chat cowork" tool that integrates over 10 LLM providers, a RAG knowledge base, and MCP tools. The software is built on a stack of Electron, React, and the Mastra framework, designed to extend AI capabilities beyond simple chat interactions.

## 🧩 Core Capabilities
The app functions as a comprehensive development and productivity workspace. It allows users to:
*   Edit project files in an integrated workspace.
*   Execute code and search the web.
*   Generate GLB models from text or images using Alibaba Tripo.
*   Generate videos with MiniMax H3/H3 Max or Alibaba Wan 3.0.
*   Create music or instrumental tracks with MiniMax Music.
*   Connect AI capabilities to messaging platforms like WeChat and Telegram.

## 🧠 Knowledge and Memory Systems
The application includes advanced local data handling and memory features:
*   **Local Knowledge Bases:** Support hybrid semantic and BM25 retrieval, optional reranking, and document/Excel parsing.
*   **Cultivation Agent:** A scheduled agent that extracts preferences, habits, and project context into a structured memory wiki.
*   **Conversation Review:** Users can review saved conversation parts, including compressed history, with adjustable playback speed and pause/resume controls.
*   **Long-term Memory:** Supports long-term cultivation memory alongside local and provider-backed speech recognition and synthesis.

## ⚙️ Technical Architecture and Integration
Built for developers, the app leverages specific frameworks and protocols to enhance functionality:

| Feature | Detail |
| :--- | :--- |
| **Framework** | Electron + React + Mastra |
| **AI Agent System** | Based on Mastra; supports streaming responses and tool calling |
| **MCP Support** | Model Context Protocol client with extensible tool capabilities |
| **Scheduled Tasks** | Run scheduled AI tasks with project context and selectable agents |
| **Skills Management** | Search, import, and manage AI skills from Git repositories or online marketplaces |
| **Process Tracking** | Track long-running shell processes with direct stop controls |

Supported AI providers include OpenAI, DeepSeek, Google, Zhipu AI, MiniMax, Ollama, LMStudio, and ModelScope. The interface supports both Chinese and English, with options for light, dark, or system modes. App state and chat data are stored locally by default.

## 🚀 Availability and Requirements
The app requires Node.js version 22.x or higher and npm or pnpm version 10.x or higher. Packaged applications are generated in the `release/build` directory. Developers should note that because the app is not signed with an Apple Developer certificate, macOS Gatekeeper may prevent the application from running on macOS systems.

#Electron #React #Mastra #AIAgent #LocalLLM #MCP

---

*Source: [DarkNoah/aime-chat](https://github.com/DarkNoah/aime-chat)*
