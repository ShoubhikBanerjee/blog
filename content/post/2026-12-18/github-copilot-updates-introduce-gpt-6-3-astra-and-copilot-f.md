---
title: "GitHub Copilot Updates Introduce GPT-6.3 Astra and Copilot Fusion Capabilities"
slug: "github-copilot-updates-introduce-gpt-6-3-astra-and-copilot-fusion-capabilities"
description: "Following the GitHub Copilot Day stream on December 15, 2026, several new features, model integrations, and efficiency improvements have been announced for the GitHub Copilot platform."
date: 2026-12-18T06:20:06+05:30
tags: [GitHub, Copilot, AI, Programming, SoftwareDevelopment]
categories: ["AI", "Artificial Intelligence", "Software Engineering", "Developer Tools"]
image: "https://blog.github.com/media/blog/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/header.png"
author: "Shoubhik Banerjee"
draft: false
---

# GitHub Copilot Updates Introduce GPT-6.3 Astra and Copilot Fusion Capabilities

Following the GitHub Copilot Day stream on December 15, 2026, several new features, model integrations, and efficiency improvements have been announced for the GitHub Copilot platform.

## 🔍 Overview
GitHub Copilot now features GPT-6.3 Astra, which is generally available and integrated into GitHub Copilot Fusion. These updates focus on improving review efforts, code scanning, and operational efficiency through new execution patterns and cloud-based tools.

## 🧩 How it works
GPT-6.3 Astra utilizes three distinct execution patterns to manage tasks:

* Single: One model performs the work.
* Cascade: An efficient model creates a draft, which is either accepted by a judge or escalated to a stronger model.
* Critique: One model drafts the work while other models review it in parallel, followed by revisions from the first model.

## ⚙️ Key details

| Feature | Status |
| :--- | :--- |
| Copilot SDK | Public Preview |
| Decision models and programmatic tool calling | Public Preview |
| Cloud sandbox (file browser, terminal, port forwarding, Tailscale) | Generally Available |
| Adaptive review effort | Generally Available |
| Secret protection AI scan | Generally Available |
| Dependency and license scans | Generally Available |
| Agent Merge | Generally Available |
| Pull request artifacts | Public Preview |
| GitHub Noodles | Technical Preview (by invitation) |

Adaptive review effort assesses each pull request for complexity and risk, categorizing reviews as Lite, Balanced, or Max. Additionally, Agent Merge can address review feedback and code scanning alerts for organizations.

## 🚀 Availability

* Copilot Fusion: Available on every plan. Users can receive 30% off usage until December 31, 2026.
* Adaptive effort: 30% automatic reviews are available until December 31, 2026.
* Standard effort level routing: Public preview allows routing to MAI Code 1.1 Flash on Windows or Qwen3.8 Flash Next in the GitHub Copilot CLI.

## 💡 Why it matters
Partnerships with the Microsoft AI for Good Lab have resulted in measurable efficiency gains for Copilot Fusion, which now provides 58% lower costs than Opus 5.5 Max with Claude Code and 41% lower energy consumption.

![figure](https://blog.github.com/images/categories/ai-and-ml.png)

![figure](https://blog.github.com/images/categories/engineering.png)

#GitHub #Copilot #AI #Programming #SoftwareDevelopment

---

*Source: [How GitHub Copilot Fusion picks a model, and other questions from GitHub Copilot Day](https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/)*
