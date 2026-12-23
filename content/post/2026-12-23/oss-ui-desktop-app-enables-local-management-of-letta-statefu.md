---
title: "OSS-UI Desktop App Enables Local Management of Letta Stateful Agents"
slug: "oss-ui-desktop-app-enables-local-management-of-letta-stateful-agents"
description: "OSS-UI is a desktop application designed to manage stateful agents built on the Letta Agent SDK. The update focuses on local accessibility, allowing users to run agents and store their memory on..."
date: 2026-12-23T22:07:08+05:30
tags: [AIAgents, Letta, OSSUI, DesktopApps, LLM, DeveloperTools]
categories: ["AI", "AI Agents", "Developer Tools", "Artificial Intelligence", "Software Development"]
image: "https://avatars.githubusercontent.com/u/177780362?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# OSS-UI Desktop App Enables Local Management of Letta Stateful Agents

OSS-UI is a desktop application designed to manage stateful agents built on the Letta Agent SDK. The update focuses on local accessibility, allowing users to run agents and store their memory on their own computers without the need for an account.

## 🔍 Overview
- OSS-UI allows users to connect model providers directly within the app and select a specific model for each chat.
- The application supports multiple operational modes, including a local runtime, Letta Cloud, or a self-hosted Letta app server.
- Each agent maintains its own chats, ensuring that conversation history is retained when users return to a session.

## 🧩 How it works
- **Permission Levels**: The app offers three distinct access modes for agent commands and file edits:
  - *Ask first*: Requests permission before executing commands or editing files.
  - *Accept edits*: Allows free file editing but asks permission before running commands.
  - *Full access*: Executes all actions without requesting permission.
- **Memory Management**: A dedicated Memory button in the sidebar displays an agent's memory files. Users can add, edit, or delete these files, with each change saved as a version.
- **Safety Checks**: Letta validates every memory change against its specific rules; if a change is not allowed, the application automatically undoes it and explains the reason to the user.
- **Context Control**: A folder chip in the message box determines the working directory for the agent, and each chat remembers its assigned folder.

## ⚙️ Key details
- **Prerequisites**: The application requires Bun; the app will prompt for it during first-time setup.
- **Model Connection**: Users can add API keys or point to local servers like Ollama or LM Studio. Providers that require subscription-based sign-in are connected via the Letta CLI using the `/connect` command.
- **Security**: API keys and server tokens are encrypted using the operating system keychain when available.
- **Configuration**: Settings can be adjusted via a `.env` file in development environments. Values saved directly in the application's Settings menu take priority over environment variables.

## 🚀 Availability
- Installers for the application are written to the `dist/` directory.
- Builds are not code signed unless specific signing configurations are set up for electron-builder.

## 💡 Why it matters
OSS-UI provides a granular, local-first interface for managing the complex state and memory of AI agents. By integrating direct file access controls and memory versioning, it allows developers to inspect and modify agent behavior with precise oversight.

#AIAgents #Letta #OSS-UI #DesktopApps #LLM #DeveloperTools

---

*Source: [letta-ai/letta-oss-ui](https://github.com/letta-ai/letta-oss-ui)*
