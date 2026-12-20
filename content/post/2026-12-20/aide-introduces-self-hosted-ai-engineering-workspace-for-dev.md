---
title: "Aide Introduces Self-Hosted AI Engineering Workspace for Developers"
slug: "aide-introduces-self-hosted-ai-engineering-workspace-for-developers"
description: "Aide is a new, self-hosted AI engineering workspace designed for trusted single-user environments, providing developers and engineers with an integrated environment for project files, auxiliary..."
date: 2026-12-20T18:07:06+05:30
tags: [Aide, AI, IDE, SelfHosted, DeveloperTools]
categories: ["AI", "Artificial Intelligence", "Software Development", "Productivity Tools"]
image: "https://avatars.githubusercontent.com/u/87317997?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Aide Introduces Self-Hosted AI Engineering Workspace for Developers

Aide is a new, self-hosted AI engineering workspace designed for trusted single-user environments, providing developers and engineers with an integrated environment for project files, auxiliary materials, dialogue, tools, plugins, and command execution.

## 🔍 Overview
As a self-hosted platform, Aide allows users to connect to local or SSH projects. The system maintains a shared identity across files, dialogues, and tools, ensuring that model responses are recorded alongside actual file writes and command exit statuses. All file proposals, approvals, execution receipts, and running tracks are saved within the context of a single task.

## 🧩 How it works
- Users can select their preferred models to understand project materials, write or modify files, call tools, and check results.
- Native desktop windows and browsers utilize the same backend service, eliminating the need to start a container for each window.
- Aide supports delegated development through project entry points, allowing for the use of DSH, Codex, Claude Code, Doubao, and WorkBuddy, as well as Aide itself.

## ⚙️ Key details
| Feature | Description |
| :--- | :--- |
| Deployment | Requires Git, Python 3.9+, Docker Engine, Docker Compose, and Buildx |
| Build Process | Uses host compilation if available or Node 24 Docker images |
| Plugin System | Plugins are independently built and installed via market or ZIP files |
| Security | Plugin protocols and tool switches do not constitute a malicious code isolation sandbox |
| Privacy | Task context, images, and tool results are shared with the specific model provider when using cloud models |

## 💡 Why it matters
- Aide is an independent project that draws design inspiration from DeepSeek Harness, but it is not an official DeepSeek product and does not promise full DSH/Cordis runtime compatibility.
- Users can verify their build and public version information through the System Software Update settings.
- Accessibility is managed by local or user-configured services; users should review directory and storage boundaries via `AIDE_LOCAL_ROOT` and workspace mounts before configuration.

#Aide #AI #IDE #SelfHosted #DeveloperTools

---

*Source: [skyelan1999/aide](https://github.com/skyelan1999/aide)*
