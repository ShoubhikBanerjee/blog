---
title: "GitHub Copilot Fusion cuts coding agent energy use by 41%"
slug: "github-copilot-fusion-cuts-coding-agent-energy-use-by-41"
description: "In a new analysis with Microsoft's AI for Good Lab, GitHub Copilot Fusion demonstrated that it can deliver frontier-level coding performance at a lower cost and energy footprint. The study found that..."
date: 2026-12-15T22:12:05+05:30
tags: [GitHubCopilot, AI, EnergyEfficiency, CodingAgents, Microsoft, Benchmarks]
categories: ["AI", "AI Agents", "Developer Tools", "Machine Learning", "Energy Efficiency"]
image: "https://blog.github.com/media/blog/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/header.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# GitHub Copilot Fusion cuts coding agent energy use by 41%

## 🔍 Overview

In a new analysis with Microsoft's AI for Good Lab, GitHub Copilot Fusion demonstrated that it can deliver frontier-level coding performance at a lower cost and energy footprint. The study found that Copilot Fusion Max used an estimated 41% less energy per attempt than the runner-up model on Terminal-Bench 4.1. This approach allows for efficient coding agent tasks without compromising on resolution rates.

## 🧩 How it works

Copilot Fusion operates by deciding and orchestrating which models to call and when, rather than relying on a single model for every task in a long coding session. It utilizes a pattern called a cascade:

*   An efficient model drafts a solution.
*   A second model checks the draft and decides whether to accept it or ask a stronger model to try again.

Across 37,447 requests, lower-cost models wrote nearly two-thirds of Copilot Fusion Max's output, substantially reducing the energy footprint. While generating tokens takes more energy than reading them, the shorter output from specialized models helps explain the lower energy use, even if it results in a slightly reduced performance compared to using a high-power model exclusively.

## ⚙️ Key details

The study evaluated coding agent configurations on Terminal-Bench 4.1, which uses automated, task-specific tests to determine success. Each configuration was evaluated five times on 66 tasks, totaling 330 attempts. The reported cost and estimated energy consumption are averaged across all attempts, including unsuccessful ones.

| Model / Configuration | Success Rate | Cost per Attempt | Estimated Energy per Attempt |
| :--- | :--- | :--- | :--- |
| Copilot Fusion Max | 71.2% (235/330) | $6.02 | 471 Wh |
| Claude Code (Opus 5.5 Max) | 65.8% (217/330) | $14.30 | 800 Wh |
| Claude Code (Kimi K3.1 Pro) | 59.7% (197/330) | $3.29 | 258 Wh |

Copilot Fusion Max achieved 18 more successful attempts than the runner-up at the time of analysis. It used 56% fewer tokens per attempt than the runner-up, while generating only 3% fewer output tokens. Most of the token gap was in input tokens; cached input tokens generally take much less energy to process.

*   **Energy Estimation Method:** Energy is estimated based on token usage and not measured directly from telemetry. Error bars correspond to the interquartile range (Q1-Q3) across representative model deployments.
*   **Open-Weight Models:** The highest-scoring open-weight entry was Claude Code with Kimi K3.1 Pro. Copilot Fusion Max had 38 more successful attempts than this configuration, a gain of 11.5 percentage points. The open-weight model wrote about 81,000 tokens per attempt, less than a third as many as Copilot Fusion Max.

## 💡 Why it matters

As noted in a survey with the Yale Program on Climate Change Communication, 80% of more than 1,000 GitHub users expressed interest in tools that make their code more energy efficient. Copilot Fusion delivers frontier-level coding performance at a lower cost, as demonstrated by benchmarks on Artificial Analysis and Terminal-Bench 4.1.

![figure](https://blog.github.com/media/blog/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/cost-and-energy-per-attempt.png)

![figure](https://blog.github.com/media/blog/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/resolution-rate-versus-cost-and-energy.png)

#GitHubCopilot #AI #EnergyEfficiency #CodingAgents #Microsoft #Benchmarks

---

*Source: [How GitHub Copilot Fusion can save energy on coding agent tasks](https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/)*
