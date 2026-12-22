---
title: "SkillLearnBench Accepted at COLM 2026 for Agent Skill Evaluation"
slug: "skilllearnbench-accepted-at-colm-2026-for-agent-skill-evaluation"
description: "SkillLearnBench, a benchmark for evaluating continual learning methods that generate agent skills for real-world tasks, has been accepted to COLM 2026. It is designed to assess how well agents can..."
date: 2026-12-22T06:20:21+05:30
tags: [SkillLearnBench, AIAgents, Benchmark, COLM2026, ContinualLearning]
categories: ["AI", "Machine Learning", "AI Agents", "Natural Language Processing", "Software Engineering"]
image: "https://avatars.githubusercontent.com/u/142838272?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# SkillLearnBench Accepted at COLM 2026 for Agent Skill Evaluation

SkillLearnBench, a benchmark for evaluating continual learning methods that generate agent skills for real-world tasks, has been accepted to COLM 2026. It is designed to assess how well agents can automatically create and refine skills to solve practical tasks.

## 🔍 Overview

SkillLearnBench is the first benchmark specifically focused on continual learning methods that automatically generate agent skills. The benchmark contains 20 tasks across 6 real-world categories and 15 sub-domains, with 100 verified instances in total. Docker is a hard requirement because every agent trial runs inside a container. To avoid API rate limits, users are advised to keep `--max-workers` at 50 or less.

## 🧩 How It Works

The benchmark evaluates four continual learning methods based on skill generation:

*   **One-Shot:** The agent generates a skill set in a single pass.
*   **Self-Feedback:** The agent generates an initial skill set, attempts the task, reviews the trajectory to identify issues, and refines the skills. This cycle repeats K=2 times without external supervision.
*   **Teacher-Feedback:** After failed attempts, the agent asks a teacher for directional guidance without revealing the ground-truth skill. The agent updates its skills and retries, regenerating the skill set up to K=3 times.
*   **Skill Creator:** Uses Claude's official skill-creator, following a structured multi-stage process that includes analyzing task intent, investigating edge cases, writing a skill specification, and validating it with automated checks.

## ⚙️ Key Details

The solving agent is powered by Claude Sonnet 4.6, while the LLM-as-judge uses GPT-5-mini. The agent can be powered by any LLM, with the codebase providing results for Claude and Gemini variants, including claude-haiku-4-5, claude-sonnet-4-6, claude-opus-4-6, gemini-3.1-flash-lite-preview, gemini-3-flash-preview, and gemini-3.1-pro-preview.

Evaluation metrics include:

*   **Task Success:** Measures the binary verifier outcome per trial.
*   **Skill Quality:** Assesses functional coverage, executability, and safety.
*   **Trajectory Quality:** Evaluates key-point recall, execution order, and completeness against the expected solution path.

## 📊 Task Distribution

The 100 instances are distributed across the following 13 specific task types:

| Task Name | Instances |
| :--- | :--- |
| python-scala-translation | 2 |
| nlp-paper-reproduction | 3 |
| dependency-vulnerability-check | 5 |
| github-repo-analytics | 5 |
| fix-security-bug | 3 |
| enterprise-information-search | 6 |
| travel-planning | 5 |
| schedule-planning | 5 |
| offer-letter-generator | 6 |
| court-form-filling | 6 |
| earthquake-plate-calculation | 6 |
| financial-analysis | 6 |
| weighted-gdp-calculation | 6 |

#SkillLearnBench #AIAgents #Benchmark #COLM2026 #ContinualLearning

---

*Source: [cxcscmu/SkillLearnBench](https://github.com/cxcscmu/SkillLearnBench)*
