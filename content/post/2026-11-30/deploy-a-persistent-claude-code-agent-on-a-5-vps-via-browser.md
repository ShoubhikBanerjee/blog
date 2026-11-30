---
title: "Deploy a persistent Claude Code agent on a $5 VPS via browser-harness"
slug: "deploy-a-persistent-claude-code-agent-on-a-5-vps-via-browser-harness"
description: "A new deployment setup allows users to run a persistent Claude Code agent on a low-cost Virtual Private Server (VPS). The system uses a browser-harness to maintain a real Chromium session, keeping..."
date: 2026-11-30T22:10:31+05:30
tags: [AIAgents, ClaudeCode, Automation, VPS, BrowserAutomation]
categories: ["AI", "AI Agents", "Automation", "Cloud Computing", "Productivity"]
image: "https://avatars.githubusercontent.com/u/192012301?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Deploy a persistent Claude Code agent on a $5 VPS via browser-harness

## 🔍 Overview
A new deployment setup allows users to run a persistent Claude Code agent on a low-cost Virtual Private Server (VPS). The system uses a browser-harness to maintain a real Chromium session, keeping cookies and logins intact. The agent state persists across reboots, and users can interact with it remotely via Telegram or a local web terminal.

## 🧩 How it works
- **Infrastructure:** Runs on any Ubuntu 22.04+ box with at least 2GB of RAM, including $5/mo VPS providers like Hetzner or DigitalOcean, as well as Mac minis and Raspberry Pis.
- **Browser Session:** Utilizes a real Chromium session via browser-harness where cookies persist and logins stick.
- **Authentication:** When Claude Code hits a login wall, 2FA, or CAPTCHA, it hands the user a live view URL and waits. This avoids credential-stuffing and brittle workarounds.
- **System Services:** Operates as three small services under systemd. Agent state lives in `/home/bux`, ensuring reboots preserve cookies, skills, and chat history.
- **Remote Access:** A Telegram bot allows users to text the agent, and a web terminal bound to localhost provides access when SSH is too much.

## ⚙️ Key details

| Component | Requirement |
| :--- | :--- |
| Hardware | Ubuntu 22.04+ with ≥2GB RAM |
| VPS Cost | $5/mo is sufficient |
| Browser Use Cloud | API key required (free tier: 3 concurrent browsers, proxies, CAPTCHA solving) |
| Anthropic | API key or Claude Max subscription |
| Telegram | Optional bot token from @BotFather |

## 🚀 Availability
- **Self-hosted:** Rent any $5 VPS and point one install script at it. Enable Telegram integration by passing `TG_BOT_TOKEN=xxx` to the installer.
- **Cloud Provisioning:** `cloud.browser-use.com` provisions a box in ~60 seconds with zero setup. Activation is a one-command `bux up` via a Claude Code skill.
- **Managed Pilot:** A $1,000/month managed pilot is available for teams running sales, support, partner onboarding, or operations in Telegram. This scoped private operator workflow is launched in 7 days, includes human handoff, and undergoes weekly tuning.
- **Use Case Targets:**
  - The demo transcript shows Telegram lead triage into a clean human handoff.
  - Agencies can use a managed implementation path for one Telegram-heavy client workflow.
  - n8n builders can use a managed operator that hands off into existing workflows and human approvals.
  - Crypto and fintech teams can package the workflow for partner, support, ecosystem, and ops teams.
- **Documentation:** The pilot scope, handoff format, and example operator rules are in the managed pilot playbook.

#AIAgents #ClaudeCode #Automation #VPS #BrowserAutomation

---

*Source: [browser-use/bux](https://github.com/browser-use/bux)*
