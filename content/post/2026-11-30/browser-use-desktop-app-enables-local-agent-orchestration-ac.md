---
title: "Browser-Use Desktop App Enables Local Agent Orchestration Across Platforms"
slug: "browser-use-desktop-app-enables-local-agent-orchestration-across-platforms"
description: "Browser-Use has released a desktop application that enables users to run a team of browser agents locally, separating the agent functionality from their existing web browser infrastructure."
date: 2026-11-30T12:08:52+05:30
tags: [AIagents, BrowserUse, Automation, DesktopApps]
categories: ["AI", "AI Agents", "Automation", "Web Browsers", "Software Development"]
image: "https://avatars.githubusercontent.com/u/192012301?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Browser-Use Desktop App Enables Local Agent Orchestration Across Platforms

Browser-Use has released a desktop application that enables users to run a team of browser agents locally, separating the agent functionality from their existing web browser infrastructure.

## 🧩 How it works
The application operates by porting user cookies into a fresh Chromium instance. This ensures that agents are logged in to every service the user is currently authenticated with, while maintaining a separation from the user's standard Chrome browser. The system is built on Browser Harness and allows users to spawn tasks from anywhere using a keyboard shortcut.

## ⚙️ Key details
- **Inbound Triggers**: Agent sessions can be triggered automatically via inbound message channels.
- **WhatsApp Integration**: Users can send and receive agent messages by texting themselves with the `@BU` tag.
- **Build Environment**: Linux packages are constructed within Docker to ensure local distribution tools do not affect the output.
- **Dependencies**: The build process requires Task (`brew install go-task`).

**Supported AI Providers**
| Provider | Access Method |
|---|---|
| Anthropic | Claude Code Subscription or API Key |
| Codex | ChatGPT Subscription or API Key |

## 🚀 Availability
The application is available for download across major operating systems:

- **macOS (Apple Silicon)**: `Browser-Use-arm64.dmg`
- **Windows (x64)**: `Browser-Use-Setup.exe`
- **Linux**: `Browser-Use-x64.AppImage` (supports in-app auto-updates)
- **Manual Installs**: `.deb` and `.rpm` packages are available on GitHub Releases.

All download links and buttons point to the latest release.

#AIagents #Browser-Use #Automation #DesktopApps

---

*Source: [browser-use/desktop](https://github.com/browser-use/desktop)*
