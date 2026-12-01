---
title: "GitHub Copilot Code Review Adds Max Tier Using Multiple Independent LLM Reviewers"
slug: "github-copilot-code-review-adds-max-tier-using-multiple-independent-llm-reviewers"
description: "GitHub’s Copilot code review now offers a new Max tier that combines multiple independent LLM reviewers to catch more bugs."
date: 2026-12-01T22:12:08+05:30
tags: [Copilot, CodeReview, LLM, AI, SoftwareEngineering]
categories: ["AI", "Artificial Intelligence", "Software Development", "Machine Learning", "Developer Tools"]
image: "https://github.blog/wp-content/uploads/2026/11/85f849f54f3addc4e52244098b988f47a71aa707256a113882161675f9f1f1fe-1920x1080-1.png?fit=1920%2C1080"
author: "Shoubhik Banerjee"
draft: false
---

# GitHub Copilot Code Review Adds Max Tier Using Multiple Independent LLM Reviewers

GitHub’s Copilot code review now offers a new Max tier that combines multiple independent LLM reviewers to catch more bugs.

## 🔍 Overview
- At a fixed price, several smaller, independent reviewers using complementary models often outperform a single reviewer powered by a stronger model.
- Copilot code review rebuilt Lite and Balanced tiers and launched a new Max tier for your highest‑stakes pull requests.

## 🧩 How it works
- Independent runs improve detection probability. If each reviewer has probability **p** of finding a particular bug, the probability that at least one of **n** independent reviewers finds it is **1 − (1 − p)^n**.
- Example with **p = 0.6**:
  - 1 run: 60% chance.
  - 2 runs (parallel): 84% chance, cost doubles.
  - 3 runs: 94% chance, cost triples.
- Review time can increase modestly because we wait for the slowest reviewer, and we start to see diminishing returns after the third run.

## ⚙️ Key details
- ReviewBench measurement shows that combining GPT‑6.1 Sol (high reasoning) and Claude Opus 5.5 raises the share of critical bugs caught at $3 per pull request from **61.3 %** to **66.2 %**, a **4.9‑percentage‑point** gain.
- Copilot code review draws on models from different providers, so it isn’t limited to one model family’s strengths and blind spots.
- Two aggregation strategies are used:
  * **Voting** – deduplicates findings, counts how many reviewers flagged each one, and suppresses findings with fewer votes than a set threshold. Voting is fast and cost‑effective because deduplication takes only one‑shot LLM calls.
  * **Agentic aggregation** – an agent reconciles findings into one review, curates and refines results, resolves disagreements, and double‑checks accuracy. This approach takes longer and costs more.
- Each model also has biases shaped by its training; some bugs remain difficult for a given model to flag, no matter how many times it reviews a pull request.

## 📊 Tier Summary
| Tier | Target pull requests |
|------|----------------------|
| Max  | Highest‑stakes pull requests |

## 🚀 Availability
- The Max tier is available for pull requests where the highest reliability is required. Lite and Balanced tiers remain for lower‑cost scenarios.


![figure](https://github.blog/wp-content/uploads/2026/11/mixing-benefit-critical-budget.png?resize=1024%2C559)

![figure](https://github.blog/wp-content/uploads/2026/11/711862915-c91a9635-7609-4e1f-b806-d56874ec519d.png?resize=1024%2C521)

![figure](https://github.blog/wp-content/uploads/2026/11/711862909-4358055c-34f2-4af2-9d46-f1940fafa4b7.png?resize=1024%2C705)

#Copilot #CodeReview #LLM #AI #SoftwareEngineering

---

*Source: [More agents, fewer blind spots: Inside GitHub Copilot code review](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)*
