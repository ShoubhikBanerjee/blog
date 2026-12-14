---
title: "shot-scraper Adds YAML-Based Video Command for Agent-Driven Web Recording"
slug: "shot-scraper-adds-yaml-based-video-command-for-agent-driven-web-recording"
description: "Earlier this year, a new **video** command was added to shot-scraper, a CLI tool for taking screenshots and interacting with web pages from the terminal. The command records a video while performing..."
date: 2026-12-14T22:09:14+05:30
tags: [shotscraper, CLI, YAML, AIAgents, WebAutomation]
categories: ["AI", "Developer Tools", "AI Agents", "Web Automation", "Terminal Applications"]
image: "https://img.youtube.com/vi/jvSoHC_Phfg/maxresdefault.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# shot-scraper Adds YAML-Based Video Command for Agent-Driven Web Recording

Earlier this year, a new **video** command was added to shot-scraper, a CLI tool for taking screenshots and interacting with web pages from the terminal. The command records a video while performing a scripted sequence of actions against a website.

## 🧩 How it works

- The `shot-scraper video` command accepts a **YAML format** that describes a sequence of actions to be taken against a website.
- As the actions execute, a video of the session is recorded.

## ⚙️ Key details

- **Tool:** shot-scraper is a terminal-based CLI for screenshots and web-page interaction.
- **New command:** `shot-scraper video` was added earlier this year.
- **Input format:** YAML describing the action sequence.
- **Agent-friendly:** The YAML format is designed to be easy for agents to write.
- **Learning path:** An agent can first read the output of `shot-scraper video --help` to learn the syntax, then generate the YAML.

## 💡 Why it matters

The format was explicitly designed so that AI agents can produce it after reading only the `--help` output, lowering the barrier for automated, agent-driven web recording workflows from the terminal.

#shot-scraper #CLI #YAML #AIAgents #WebAutomation

---

*Source: [shot-scraper video, to help agents make videos of their work (Datasette Advent Day 13)](https://simonwillison.net/2026/Dec/13/shot-scraper-video/)*
