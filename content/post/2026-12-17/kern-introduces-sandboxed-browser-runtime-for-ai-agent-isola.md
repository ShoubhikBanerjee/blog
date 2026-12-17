---
title: "Kern introduces sandboxed browser runtime for AI agent isolation"
slug: "kern-introduces-sandboxed-browser-runtime-for-ai-agent-isolation"
description: "Kern has introduced a rootless, daemonless runtime for containers, AI agent sandboxes, and isolated browsers. This development includes the Kern Browser, a specialized tool that allows AI agents to..."
date: 2026-12-17T18:15:59+05:30
tags: [AIAgents, Kern, ContainerSecurity, Automation, Rootless]
categories: ["AI", "AI Agents", "Container Technology", "Security", "Development Tools"]
image: "https://avatars.githubusercontent.com/u/261469463?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Kern introduces sandboxed browser runtime for AI agent isolation

Kern has introduced a rootless, daemonless runtime for containers, AI agent sandboxes, and isolated browsers. This development includes the Kern Browser, a specialized tool that allows AI agents to drive Chromium within a sandboxed environment, ensuring that only specific hosts are reachable and user data remains secure.

## 🧩 How it works
The core workflow for the Kern Browser involves three main steps:
- **Launch:** Running `kern browser web` starts Chromium inside a kern container and prints a DevTools (CDP) address on the local machine.
- **Connection:** Your agent (such as Claude Code, Codex, or a custom script) connects to the DevTools port. This can be done via Playwright MCP or other CDP clients like Puppeteer and browser-use.
- **Monitoring:** Users can watch the browser live using the `--desktop` flag, which provides a Desktop link for control and a View-only link, each protected by its own password. Users can take over control at any time.

## ⚙️ Key details
- **Isolation:** Chromium runs with its own sandbox inside a kern container, operating rootless and isolated from user files and logged-in browsers.
- **Egress Control:** The `--egress-allow` flag restricts network access to a comma-separated list of hosts, including subdomains. For example, `--egress-allow wikipedia.org,wikimedia.org` restricts the agent to those domains only.
- **Persistence:** The `--profile NAME` flag keeps logins between runs.
- **Performance:** The first start downloads the browser image (approx. 365 MB) once. On a Linux machine, the process from an empty home directory, including the download, takes about 46 seconds.
- **Model Compatibility:** Supports any agent or model, local or cloud-based. The provided examples include Claude Code, Codex, and Qwen2.5-7B running locally via llama.cpp on a Mac GPU.

## 💡 Why it matters
This runtime allows developers to run untrusted code and AI agent tool calls under kernel-enforced isolation. By providing a static binary with no daemon and full NVIDIA GPU support, Kern enables secure automation where agents can navigate the web without exposing sensitive credentials or system files to the model.

#AIAgents #Kern #ContainerSecurity #Automation #Rootless

---

*Source: [getkern/kern](https://github.com/getkern/kern)*
