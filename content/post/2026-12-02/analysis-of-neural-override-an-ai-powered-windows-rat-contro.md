---
title: "Analysis of Neural Override: An AI-Powered Windows RAT Controlled via Telegram"
slug: "analysis-of-neural-override-an-ai-powered-windows-rat-controlled-via-telegram"
description: "Researchers have identified and analyzed Neural Override, a Python-based remote access Trojan (RAT) for Windows controlled through Telegram, featuring an AI-powered autopilot that executes attacks..."
date: 2026-12-02T22:12:35+05:30
tags: [NeuralOverride, MalwareAnalysis, TelegramRAT, AIThreats, Cybersecurity]
categories: ["AI", "Cybersecurity", "AI Threats", "Malware Analysis"]
image: "https://unit42.paloaltonetworks.com/wp-content/uploads/2026/12/AdobeStock_799983387-1-1-scaled.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Analysis of Neural Override: An AI-Powered Windows RAT Controlled via Telegram

Researchers have identified and analyzed Neural Override, a Python-based remote access Trojan (RAT) for Windows controlled through Telegram, featuring an AI-powered autopilot that executes attacks without attacker input. Tracking five successive builds over one month by pivoting on a shared Telegram bot token, analysts observed the malware evolve from a basic eight-command Telegram bot to a 61-capability framework.

## 🔍 Overview

- Neural Override operates as a RAT targeting Windows systems.
- It is controlled through Telegram and uses an LLM backend on OpenRouter.
- Five successive builds were tracked over a one-month period using a shared Telegram bot token, operator chat ID, and OpenRouter API key.
- The malware evolved from an eight-command Telegram bot (Build 1) to a framework containing up to 92 command tokens in the v9.2 executable (Build 5).

## 🧩 How it works

- The background thread `autopilot_loop()` fires every 300 seconds to collect the host's system state (hostname, OS, IP address, running processes, disk usage).
- This data is sent to OpenRouter's free-tier API using a Ukrainian-language prompt asking the model to propose an optimal action plan for maximum damage/control.
- The model returns a JSON-formatted plan, which `execute_plan()` iterates through by calling the `handle_command()` dispatcher.
- Both manual and automated paths use `ask_ai()`, which attempts to load DialoGPT-medium locally first before falling back to OpenRouter.

| Build / Version | Characteristics | Capabilities / Commands |
| --- | --- | --- |
| Build 1 | Straightforward Telegram bot with no AI integration | 8 commands |
| Build 2 | Added OpenRouter connection and autopilot loop | 11 new capabilities (19 total) |
| Build 5 (v9.2/v9.3) | Standalone 214 MB Windows binary packaging the v9 codebase | 61 to 92 command tokens |

## ⚙️ Key details

- Around two-thirds of the codebase consists of functions that either do nothing beyond sending a status message or hand everything off to the LLM at runtime.
- The fastest jump in capabilities went from 19 to 61 in under 24 hours, showing possible signs of AI-assisted code generation.
- The system prompt identifies itself as Neural Override v9.3 bot-helper and lists available commands, including `scada_attack` and `apocalypse`.
- The code reveals an undetermined capability to execute attacks against SCADA systems through a separate module named `scada_commander.py` that has not yet been discovered in the wild.

## 💡 Why it matters

- When the autopilot is enabled, the attacker does not need to be present; the LLM picks what to do and the RAT executes it.
- The malware autonomously runs ransomware, distributed denial-of-service (DDoS) attacks, credential theft, persistence routines, and SCADA commands based on AI recommendations.
- Actual execution functions successfully encrypt files, establish persistence, hit databases for credential theft, and flood traffic during DDoS attacks.

![figure](https://unit42.paloaltonetworks.com/wp-content/uploads/2026/11/06_Malware_Category_1920x900-8-786x368.jpg)

#NeuralOverride #MalwareAnalysis #TelegramRAT #AIThreats #Cybersecurity

---

*Source: [Neural Override: The Evolution of a Python RAT That Uses AI to Plan Its Own Attacks and Target SCADA Systems](https://unit42.paloaltonetworks.com/neural-override-ai-telegram-rat/)*
