---
title: "Malicious Use of OpenCode AI Agent in ClickFix Cryptocurrency Campaign"
slug: "malicious-use-of-opencode-ai-agent-in-clickfix-cryptocurrency-campaign"
description: "A ClickFix campaign targeting cryptocurrency users abuses the legitimate OpenCode app to deliver malicious instructions to AI agents through scripts installed on compromised Windows systems."
date: 2026-12-10T22:09:02+05:30
tags: [OpenCode, Malware, AIagents, PowerShell, Cryptocurrency]
categories: ["AI", "Cybersecurity", "AI Agents", "Malware", "Software Threats"]
image: "https://www.bleepstatic.com/content/hl-images/2026/10/21/robot.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Malicious Use of OpenCode AI Agent in ClickFix Cryptocurrency Campaign

A ClickFix campaign targeting cryptocurrency users abuses the legitimate OpenCode app to deliver malicious instructions to AI agents through scripts installed on compromised Windows systems.

## 🔍 Overview
- ClickFix campaign targeting cryptocurrency users abuses the legitimate OpenCode app to deliver malicious instructions to AI agents via scripts on compromised Windows systems.
- Attack begins on a cryptocurrency price website displaying a fake CAPTCHA that tricks users into running a PowerShell command via the Windows Run dialog.

## 🛠️ How the Infection Works
- The PowerShell command downloads a tool that:
  * Installs a malicious Chrome‑based extension (appears as “PDF Viewer 1.0.5”) on Chrome, Edge, Brave, Opera.
  * Installs the OpenCode application if it is not already present.
  * Creates a scheduled task named **PDFViewerMaintenance** for persistence; the task can download a fresh copy every hour and restore the extension and OpenCode if removed.
- OpenCode is an open‑source AI coding agent that can connect to various large language models, read/modify files, and execute commands on the host.
- In this campaign the attacker configures OpenCode to use free‑tier models and supplies natural‑language prompts that tell the agent to perform malicious operations instead of hard‑coding them in the malware.

## ⚙️ Key Components

| Component | Function |
|-----------|----------|
| ClickFix fake CAPTCHA | Triggers user‑initiated PowerShell command |
| PowerShell downloader | Pulls tool that installs extension and OpenCode |
| OpenCode AI agent | Executes attacker‑supplied prompts on the victim machine |
| Malicious Chrome extension “PDF Viewer 1.0.5” | Steals cookies, browsing history, form data; takes screenshots; injects remote JavaScript; performs cross‑origin requests |
| Scheduled task **PDFViewerMaintenance** | Provides hourly persistence and restores the extension/OpenCode |
| C2‑controlled prompts | Direct AI to collect system info, browser cookies, archive and upload them; fallback prompts retrieved from a GitHub repo if C2 unavailable |

## 📡 Attack Flow
- User visits crypto price site → fake CAPTCHA → runs PowerShell command.
- Command downloads installer → places OpenCode and malicious extension → creates scheduled task.
- Attacker sends natural‑language prompt to OpenCode (e.g., “collect system info and browser cookies”) → AI performs file access, archiving, upload.
- If the C2 server cannot be reached, the task runner fetches a distinct prompt from a public GitHub repository.

## 🛡️ Mitigation Recommendations
- Do not execute commands from CAPTCHA pages; legitimate CAPTCHAs never request such actions.
- Delete the **PDFViewerMaintenance** scheduled task before removing the extension or OpenCode, because the task will restore them within an hour.
- Organizations should consider:
  * Restricting execution of unauthorized scripts and executables.
  * Enabling PowerShell script‑block logging.
  * Enforcing Constrained Language Mode where possible.

![figure](https://www.bleepstatic.com/c/w/CTOGuide-to-AI_970.jpg)

![figure](https://www.bleepstatic.com/images/news/u/1220909/2026/December/overview(1).jpg)

#OpenCode #Malware #AIagents #PowerShell #Cryptocurrency

---

*Source: [ClickFix attacks install OpenCode AI agent to steal victim’s data](https://www.bleepingcomputer.com/news/security/clickfix-attacks-install-opencode-ai-agent-to-steal-victims-data/)*
