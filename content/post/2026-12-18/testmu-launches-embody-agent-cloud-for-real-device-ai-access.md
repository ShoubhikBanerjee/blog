---
title: "TestMu Launches Embody Agent Cloud for Real Device AI Access"
slug: "testmu-launches-embody-agent-cloud-for-real-device-ai-access"
description: "TestMu has introduced Embody Agent Cloud, an agent sandbox that provides AI agents with access to real devices and operating systems through a single Model Context Protocol (MCP) server."
date: 2026-12-18T18:32:31+05:30
tags: [AIAgents, TestMu, MCP, MobileTesting, Automation]
categories: ["AI", "AI Agents", "Software Testing", "Developer Tools", "Cloud Computing"]
image: "https://avatars.githubusercontent.com/u/27130435?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# TestMu Launches Embody Agent Cloud for Real Device AI Access

TestMu has introduced Embody Agent Cloud, an agent sandbox that provides AI agents with access to real devices and operating systems through a single Model Context Protocol (MCP) server.

## 🧩 How it works
The system allows AI agents to interact with physical and virtual hardware as a person would. Agents can see the screen, tap, type, click, run commands, install builds, and read device logs. After the task is completed, the agent releases the machine or closes the browser, and the environment is wiped for the next user.

For web-only tasks, a dedicated browser skill connects Playwright or Puppeteer directly to cloud Chrome over CDP. This browser functionality operates independently of the MCP server used for machine access. Browser sessions and machine leases share a common credit system and concurrency limit.

## ⚙️ Key details
Installation is handled by the command `npx @testmuai/embody`, which adds the MCP server to supported AI clients and installs the necessary skills. This command works with Claude Code, Cursor, VS Code / GitHub Copilot, Codex CLI, Gemini CLI, Claude Desktop, and any MCP client that supports Streamable HTTP. Installation itself does not consume credits.

| Resource | Description |
| :--- | :--- |
| `real-ios` | A real iPhone that provides hardware with real performance, showing what the iOS Simulator cannot |
| iOS Simulator | Available on a macOS VM |
| Android | Includes real Android phones and Android emulators |
| Linux | Access to Linux machines |
| Browser | Cloud Chrome browser |

## 🚀 Availability
Users can sign in via OAuth with their TestMu AI account in the browser. For CI/CD pipelines, authentication is managed by sending `Authorization: Basic base64(username:access_key)` from secrets. 

For users without a TestMu AI account, the system can initiate a free trial after asking for confirmation. This trial provides 60 minutes and 100 credits for the Android emulator, Linux, and macOS with the iOS Simulator. The free trial does not include browser access or sign-up requirements and provides a link to migrate work to a real account. The free plan also includes TestMu Embody credits.

#AIAgents #TestMu #MCP #MobileTesting #Automation

---

*Source: [LambdaTest/embody](https://github.com/LambdaTest/embody)*
