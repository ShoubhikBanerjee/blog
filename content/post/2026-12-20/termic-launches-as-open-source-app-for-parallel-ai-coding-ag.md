---
title: "Termic launches as open-source app for parallel AI coding agents"
slug: "termic-launches-as-open-source-app-for-parallel-ai-coding-agents"
description: "Termic is a free, open-source desktop application that runs AI coding-agent CLIs side by side, with each agent isolated in its own git worktree and an optional per-task sandbox cage. It is an..."
date: 2026-12-20T22:07:03+05:30
tags: [Termic, OpenSource, AIAgents, Coding, Linux, macOS]
categories: ["AI", "AI Agents", "Developer Tools", "Open Source", "Coding"]
image: "https://avatars.githubusercontent.com/u/2630797?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Termic launches as open-source app for parallel AI coding agents

Termic is a free, open-source desktop application that runs AI coding-agent CLIs side by side, with each agent isolated in its own git worktree and an optional per-task sandbox cage. It is an open-source alternative to Conductor.build that executes real CLI binaries without an SDK middleman.

## 🔍 Overview
Termic allows developers to run multiple AI coding agents in parallel on the same branch. It operates by spawning the actual binary executables for agents such as `claude`, `codex`, `agy` (Antigravity), `copilot`, and `grok`, rather than using vendor SDKs. This design ensures that inference is handled through existing Pro or Max plans. The application supports broadcasting a single prompt to all active agents and uses a work-done indicator to signal completion.

## 🧩 How it works
The core functionality relies on running the real CLIs in separate git worktrees. This isolation allows for parallel development without conflict. The application includes an in-app diff tool, find-in-files capability, themes, and parallel tabs. For macOS users, Termic integrates with a Seatbelt sandbox. On Linux, the sandbox feature is unavailable, so the application provides a Docker mode to cage agents in a container.

| Component | Function |
| :--- | :--- |
| Git worktrees | Isolation for individual agent tasks |
| Seatbelt sandbox | Per-task macOS security cage |
| Docker mode | Container-based sandboxing for Linux |
| Work-done indicator | Signals agent completion |

## ⚙️ Key details
Termic is designed to provide immediate access to new features as they ship, running on the user's own infrastructure.
* **macOS**: The app is signed with a Developer ID certificate and notarized by Apple, bypassing Gatekeeper warnings. It is distributed as a `.dmg` file.
* **Linux**: The app is distributed as an AppImage, signed with ed25519. It places the executable in `~/Applications/Termic.AppImage`. Users can use the AppImage's built-in updater by clicking a release pill in the top-right corner.
* **Wayland**: If fonts render thin on Linux, users can force X11 by setting `GDK_BACKEND=x11` before the launch command or in the `.desktop` file.
* **Source Build**: Developers can build from source using `git clone`, followed by `make setup` and `make install`. Linux build dependencies include build-essential, webkit2gtk, gtk3, and rust.

## 🚀 Availability
Users can install Termic on macOS using Homebrew or a shell script, and on Linux via a shell script.
* **macOS Homebrew**: `brew install --cask simion/termic/termic`
* **macOS Script**: `curl -fsSL https://termic.dev/install.sh | sh`
* **Linux Script**: `curl -fsSL https://termic.dev/install.sh | sh`

#Termic #OpenSource #AIAgents #Coding #Linux #macOS

---

*Source: [simion/termic](https://github.com/simion/termic)*
