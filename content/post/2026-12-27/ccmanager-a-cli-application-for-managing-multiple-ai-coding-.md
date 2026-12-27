---
title: "CCManager: A CLI Application for Managing Multiple AI Coding Assistant Sessions"
slug: "ccmanager-a-cli-application-for-managing-multiple-ai-coding-assistant-sessions"
description: "CCManager has received an update as a CLI application designed for managing multiple AI coding assistant sessions across Git worktrees and projects."
date: 2026-12-27T06:07:27+05:30
tags: [CCManager, CLI, AICoding, GitWorktrees]
categories: ["AI", "Developer Tools", "AI Assistants", "Software Development"]
image: "https://avatars.githubusercontent.com/u/54230093?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# CCManager: A CLI Application for Managing Multiple AI Coding Assistant Sessions

CCManager has received an update as a CLI application designed for managing multiple AI coding assistant sessions across Git worktrees and projects.

## 🔍 Overview
- Runs multiple AI assistant sessions in parallel across different Git worktrees
- Multi-project support to manage multiple git repositories from a single interface
- Supports multiple AI coding assistants including Claude Code, Gemini CLI, Codex CLI, Cursor Agent, Copilot CLI, Cline CLI, OpenCode, and Kimi CLI
- Completely self-contained and works out of the box without needing to install or configure tmux

## ⚙️ Key details
- Switch between sessions seamlessly
- Visual status indicators for session states (busy, waiting, idle)
- Create, merge, and delete worktrees from within the app
- Restore sessions after a restart by reopening sessions that were running when CCManager last exited or crashed
- Copy Claude Code session data between worktrees to maintain conversation context
- .worktreeinclude support to carry gitignored project files (.env, local certs) into newly created worktrees
- Configurable keyboard shortcuts and state detection strategies for different CLI tools
- Command presets with automatic fallback support
- Status change hooks for automation and notifications
- Devcontainer integration
- Auto Approval (experimental): Automatically approve safe prompts using AI verification
- Shows actual state of each Claude Code session directly in the menu (Waiting: Claude is asking for user input; Busy: Claude is processing; Idle: Ready for new tasks)
- Shortcuts must use a modifier key (Ctrl) except for special keys like Escape
- Key controls include Ctrl+E to return to menu from active session and Escape to cancel or go back in dialogs

## 🚀 Availability
- Available via npm: `npm install -g ccmanager`
- Run using `ccmanager` or `npx ccmanager`

#CCManager #CLI #AICoding #GitWorktrees

---

*Source: [kbwo/ccmanager](https://github.com/kbwo/ccmanager)*
