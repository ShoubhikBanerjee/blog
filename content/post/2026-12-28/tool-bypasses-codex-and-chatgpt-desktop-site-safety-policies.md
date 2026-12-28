---
title: "Tool Bypasses Codex and ChatGPT Desktop Site-Safety Policies"
slug: "tool-bypasses-codex-and-chatgpt-desktop-site-safety-policies"
description: "A new GitHub release provides a patcher to bypass site-safety and URL policies for Codex and ChatGPT Desktop on local machines. The project explicitly states it is not affiliated with OpenAI and does..."
date: 2026-12-28T18:10:32+05:30
tags: [Codex, ChatGPT, BrowserAutomation, OpenAI, ComputerUse]
categories: ["AI", "AI Agents", "Automation", "Developer Tools", "System Configuration"]
image: "https://avatars.githubusercontent.com/u/9550506?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Tool Bypasses Codex and ChatGPT Desktop Site-Safety Policies

A new GitHub release provides a patcher to bypass site-safety and URL policies for Codex and ChatGPT Desktop on local machines. The project explicitly states it is not affiliated with OpenAI and does not perform man-in-the-middle (MITM) attacks on chatgpt.com.

## 🔍 Overview
The tool addresses two separate security gates that prevent access to specific websites:
- **Codex / Browser Use**: Prevents access to sites like Taobao, 1688, and Pixiv via a cloud-based check.
- **Computer Use**: Prevents usage on specific URLs via a different binary and error mechanism.

## 🧩 How it works
The bypass operates independently of Chrome-extension permissions or standard settings changes:
- **Cloud Site-Status Check**: Allowing sites in Settings or `~/.codex/browser/config.toml` does not override the cloud `site_status` check. The installer (`./install.sh`) enables a flag that skips the `check-url-site-status` routine.
- **Persistence**: Since ChatGPT updates can rewrite `~/.codex/config.toml`, the default installation includes a watcher that re-applies the patch.
- **Local Plugin Editing**: In Browser Use, the tool edits the local plugin cache to ignore `Page.navigationBlocked` events while the bypass flag is active. App updates may overwrite this file, requiring the `--persist` guard to restore functionality.
- **Computer Use Mechanism**: This component uses a different binary where `BROWSER_USE_SECURITY_MODE` does not apply. Instead, it relies on the Aura URL policy or URL blocklist, returning a `blockedURL` Sky error (-10015). The installer for Computer Use (`./install-computer-use.sh`) addresses this specific path.

## ⚙️ Key details
- **Scope**: Once local-testing mode is enabled, the cloud site-safety check is skipped for all `http://` and `https://` hosts. Users do not need to run `--allow` per site for site-safety policy bypass, though `--preset` and `--allow` still manage local origin allowlists.
- **Localhost Exemption**: Localhost (`localhost`) and `127.0.0.1` addresses were already exempt from the `site_status` check prior to the bypass.
- **Caveats**: If opening a site works but clicking a feature fails with "browser security policy" errors, it may not be a `site_status` issue. The tool patches `browser-service.mjs` to ignore `browser_navigation_blocked` events, but a new thread must be started after installation.
- **System Requirements**: 
  - Disabling System Integrity Protection (SIP) is **not** required.
  - On Apple Silicon devices, Developer Mode must be enabled in System Settings, followed by a restart. The installation script exits with code 2 if Developer Mode is off.

## 🚀 Availability
- **Verified Version**: Confirmed working on ChatGPT.app `26.924.22138`.
- **Installation**: Requires running `./install.sh` and `./install-computer-use.sh`, followed by a full quit (Cmd+Q) and starting a new Computer Use turn.
- **Distribution**: The GitHub release ships only the patcher, not a redistributed ChatGPT.app.

#Codex #ChatGPT #BrowserAutomation #OpenAI #ComputerUse

---

*Source: [leixyou/bypass-codex-site-safety](https://github.com/leixyou/bypass-codex-site-safety)*
