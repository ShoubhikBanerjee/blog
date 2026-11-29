---
title: "DeepSeek Harness Adds Windows Desktop Automation via MCP Bridge"
slug: "deepseek-harness-adds-windows-desktop-automation-via-mcp-bridge"
description: "DeepSeek Harness now includes Windows desktop automation, enabling agents to observe and control a PC."
date: 2026-11-29T22:08:58+05:30
tags: [DeepSeek, MCP, DesktopAutomation, Windows]
categories: ["AI", "Artificial Intelligence", "Software Development", "Productivity Tools", "Windows"]
image: "https://avatars.githubusercontent.com/u/289882298?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# DeepSeek Harness Adds Windows Desktop Automation via MCP Bridge

DeepSeek Harness now includes Windows desktop automation, enabling agents to observe and control a PC.

## 🔍 Overview
- The plugin connects CursorTouch/Windows-MCP to DSH by mounting a loader row against the MCP client bridge inside DeepSeek Harness.
- No reimplemented protocol client; the plugin is a carrier bundle.
- The bridge exposes 18 tools (21 upstream minus the three excluded).

## 🧩 How it works
- The MCP client bridge already ships inside DeepSeek Harness; the plugin mounts it without a second copy of the MCP SDK.
- Desktop interaction is controlled per session via the Computer Use pill in the composer.
- A session starts blind; granting in one chat does not hand the desktop to another.
- Switching the pill off is a hard switch; calls to missing tools are refused live.

## ⚙️ Key details
- Tools:
  - `mcp__windows__Screenshot`: Capture the screen; the image lands as an attachment.
  - `mcp__windows__Snapshot`: Capture an accessibility tree.
  - `mcp__windows__DisplayInventory`: Enumerate displays and geometry.
  - `mcp__windows__Click` / `Move` / `Scroll`: Mouse input.
  - `mcp__windows__Type` / `Shortcut`: Keyboard input.
  - `mcp__windows__Wait` / `WaitFor`: Sleep or wait for a UI condition.
  - `mcp__windows__Scrape`: Fetch a web page’s content; optionally scrape the active tab’s DOM.
  - `mcp__windows__MultiSelect` / `MultiEdit`: Batch element selection/edits.
  - `mcp__windows__Clipboard`: Read/write the clipboard.
  - `mcp__windows__Process`: List, start and stop processes.
  - `mcp__windows__Notification`: Raise a Windows toast notification.
  - `mcp__windows__Registry`: Read/write registry values.
  - `mcp__windows__ControlStatus`: Control-loop state; cannot be disabled.
  - `mcp__windows__App`: Launch/switch apps (excluded by default).
  - `mcp__windows__PowerShell` / `FileSystem`: Excluded by default.
  - `windows_mcp_doctor`: Explains missing tool errors.
- The plugin page now includes a Featured plugins tab, allowing one‑click installation of the `dsh-featured` plugin.

## 🚀 Availability
- Verified on Windows 11 with DSH Desktop 0.2.0‑rc.2.
- The bridged server advertises 18 tools after excluding the three defaults.

## 💡 Why it matters
- Agents can capture screenshots, control the mouse and keyboard, and query the system state without needing a separate protocol implementation.
- Fine‑grained per‑session permissions give users control over desktop access.

#DeepSeek #MCP #DesktopAutomation #Windows

---

*Source: [helloHub1212/dsh-windows-mcp](https://github.com/helloHub1212/dsh-windows-mcp)*
