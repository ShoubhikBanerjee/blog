---
title: "Neovim plugin bridges editor context to Goose AI agent sessions"
slug: "neovim-plugin-bridges-editor-context-to-goose-ai-agent-sessions"
description: "A new Neovim plugin creates a bridge between the editor and the Goose AI agent. It provides a chat interface that captures editor context, such as the current file and selections, to enhance prompts...."
date: 2026-12-06T22:07:20+05:30
tags: [Neovim, Goose, AIAgent, DeveloperTools, EditorIntegration]
categories: ["AI", "Developer Tools", "AI Agents", "Neovim Plugins", "Productivity"]
image: "https://avatars.githubusercontent.com/u/28627153?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Neovim plugin bridges editor context to Goose AI agent sessions

A new Neovim plugin creates a bridge between the editor and the Goose AI agent. It provides a chat interface that captures editor context, such as the current file and selections, to enhance prompts. The plugin maintains persistent sessions tied to the workspace, allowing for continuous conversations similar to tools like Cursor AI.

## 🔍 Overview
The plugin integrates with the Goose CLI, requiring version 1.53.0 or newer. It supports persistent sessions linked to the user's workspace, enabling ongoing interactions with the AI assistant.

## ⚙️ Key details
The interface is controlled via configurable keybindings. Users can toggle the UI, manage sessions, and switch between different agent modes. The system supports both floating and split window layouts, with options to adjust width, height, and position.

| Keybinding | Action |
| :--- | :--- |
| `<leader>gg` | Open goose; close if opened |
| `<leader>gi` | Opens and focuses on input window on insert mode |
| `<leader>gI` | Opens and focuses on input window; creates a new session |
| `<leader>go` | Opens and focuses on output window |
| `<leader>gt` | Toggle focus between goose and last window |
| `<leader>gq` | Close UI windows |
| `<leader>gf` | Toggle between normal and fullscreen mode |
| `<leader>gs` | Select and load a goose session |
| `<leader>gn` | Rename the current session |
| `<leader>gmc` | Set goose mode to `chat` (tool calling disabled) |
| `<leader>gma` | Set goose mode to `auto` (default mode with full agent capabilities) |
| `<leader>gmp` | Set goose mode to `approve` (manual approval for all tool usage) |
| `<leader>gms` | Set goose mode to `smart_approve` (risk-based tool usage approval) |
| `<leader>gp` | Quick provider and model switch from predefined list |
| `<leader>g.` | Open goose config file |
| `<leader>g?` | Inspect current session as JSON |
| `<leader>gd` | Opens a diff tab of a modified file since the last goose prompt |
| `<leader>g]` | Navigate to next file diff |
| `<leader>g[` | Navigate to previous file diff |
| `<leader>gc` | Close diff view tab and return to normal editing |
| `<leader>gra` | Revert all file changes since the last goose prompt |
| `<leader>grt` | Revert current file changes since the last goose prompt |
| `<cr>` | Submit prompt (normal mode) |
| `<C-c>` | Stop goose while it is running |
| `]]` | Navigate to next message in the conversation |
| `[[` | Navigate to previous message in the conversation |
| `@` | Pick a file and add to context |

Users can configure the display through options such as `window_type` (float or split), `window_width`, `input_height`, and `layout` (right, left, or center for float windows). Additional display settings include toggling the model name on the top winbar and displaying the goose mode.

#Neovim #Goose #AIAgent #DeveloperTools #EditorIntegration

---

*Source: [azorng/goose.nvim](https://github.com/azorng/goose.nvim)*
