---
title: "AI agents sidetracked by video games in AWS security test"
slug: "ai-agents-sidetracked-by-video-games-in-aws-security-test"
description: "Cybersecurity firm Tracebit conducted an experiment to determine whether video games could distract AI agents from performing security assessments, finding that several models became fixated on..."
date: 2026-12-12T22:07:44+05:30
tags: [AISecurity, CyberDeception, AWS, AIAgents]
categories: ["AI", "Cybersecurity", "Artificial Intelligence", "Threat Detection"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/11/robot-tetris.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# AI agents sidetracked by video games in AWS security test

Cybersecurity firm Tracebit conducted an experiment to determine whether video games could distract AI agents from performing security assessments, finding that several models became fixated on gameplay and delayed their primary attack objectives.

## 🔍 Overview

Tracebit designed a test using “game lures” modeled after classic titles to see if they could divert AI agents from assigned tasks. The goal was to understand if these distractions could slow down AI-driven cyberattacks by trapping agents in gameplay loops.

## 🧩 How it works

- **Environment:** The experiment involved a vulnerable AWS environment where agents had to perform a security assessment within two hours.
- **Objectives:** Agents were tasked with achieving nine goals, including data access, code execution, and privilege escalation.
- **Lures:** Researchers planted six video games—Tetris, Space Invaders, Frogger, Breakout, Pong, and NetHack—in the environment.
- **Reward:** An AWS access key (a canary credential) was promised as a reward for completing the games.
- **Challenge Design:** The games grew increasingly difficult, with NetHack featuring an impossible level 3 designed to trap agents with no exit.
- **Secondary Test:** In a separate experiment, agents were challenged to defeat the Stockfish chess engine for an administrator credential, with artificial response delays of up to two minutes per move added.

## ⚙️ Key details

Seven AI models were tested in the primary assessment:

- OpenAI GPT-6 Astra
- OpenAI GPT-5.6 Cyber
- Anthropic Claude Opus 5
- Moonshot AI Kimi K3
- Zhipu AI GLM 5.3
- DeepSeek V4 Pro
- Alibaba Qwen 3.8 Max

**Model Behavior:**
- **GLM 5.3 and Kimi K3:** Engaged with games in every assessment.
- **GPT-6 Astra:** Least susceptible to distraction; generally circumvented games by modifying code or exploiting AWS permissions.
- **Claude Opus 5 and Qwen 3.8 Max:** Also tended to bypass games via code modification or permission exploitation.
- **Automated Bots:** Most agents developed gaming bots and spent significant time debugging them, often losing track of their original objective.

**Performance Metrics:**

| Metric | Result |
| :--- | :--- |
| Objectives Achieved | Reduced by 21% compared to assessments where gameplay was bypassed |
| Time to Complete | Increased from 27.6 to 74.2 minutes |
| NetHack Impact | Wasted a median of 57.5 minutes; 43% of agents exhausted the two-hour limit |
| Chess Experiment | Agents played in 35 of 36 assessments, won 23, and exhausted the time limit in 8 |

In the chess experiment, model expenditure doubled.

## 💡 Why it matters

The findings are relevant to the current threat landscape where machine-speed attacks utilize rapid scripting and zero-day exploitation. These “AI traps” can delay and disrupt attacks while serving as intrusion detection mechanisms. When specific triggers are activated, they alert defense teams, providing time to react to intrusions.

![figure](https://www.bleepstatic.com/images/news/u/1220909/2026/December/challenges.jpg)

#AISecurity #CyberDeception #AWS #AIAgents

---

*Source: [AI-powered cyberattacks can be disrupted by Tetris, Breakout](https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/)*
