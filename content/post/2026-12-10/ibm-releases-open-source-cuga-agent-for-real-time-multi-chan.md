---
title: "IBM Releases Open-Source CUGA Agent for Real-Time Multi-Channel Notifications"
slug: "ibm-releases-open-source-cuga-agent-for-real-time-multi-channel-notifications"
description: "IBM has released CUGA, an open-source Configurable Generalist Agent harness that monitors development workflows and reports to multiple chat platforms. The system addresses the demand for personal..."
date: 2026-12-10T22:09:02+05:30
tags: [IBM, AIagents, OpenSource, DevTools]
categories: ["AI", "AI Agents", "Software Development", "Open Source"]
image: "https://cdn-uploads.huggingface.co/production/uploads/649d9ad1500fd8d51a675a93/bU3HqSuURgkn_11rg9haM.png"
author: "Shoubhik Banerjee"
draft: false
---

# IBM Releases Open-Source CUGA Agent for Real-Time Multi-Channel Notifications

IBM has released CUGA, an open-source Configurable Generalist Agent harness that monitors development workflows and reports to multiple chat platforms. The system addresses the demand for personal agents that remain always on and interact through familiar channels like Telegram, a trend popularized by the early 2026 OpenClaw project. CUGA achieved a #1 ranking on both AppWorld and WebArena benchmarks. The software allows developers to write only the agent component and install it via pip, with built-in support for various tools, policies, and model settings.

## 🔍 Overview

CUGA operates as an agent harness that plans, executes tools and code, and verifies each step of a task. It supports multiple interaction channels, allowing a single agent to respond in Discord, Slack, WhatsApp, Telegram, and the CUGA web chat. The agent maintains context by replying in the same thread as the original question. Developers can deploy specific agents, such as a GitHub Watcher, to monitor repositories and send automated reports to team channels.

## ⚙️ Key Details

The CUGA runtime relies on an events service that functions outside the core agent, allowing it to sit in front of agents built with or without CUGA. This service does not call an LLM; instead, it validates events, manages schedules, tracks already-posted information, and keeps secrets like tokens away from the agent. Triggers for the agent include:

- **CRON**: Starts on a schedule, such as a daily report at 09:00.
- **PUSH**: Activates on a change in another system, using 42 built-in triggers or any webhook.
- **POLL**: Activates when CUGA checks a tool, such as a check every 30 minutes.

The system supports tools based on OpenAPI, MCP, and LangChain standards.

## 🧩 How it works

A typical workflow for a GitHub Watcher agent monitoring CUGA repositories involves three primary interactions. The agent is restricted to reading GitHub data and does not comment, add labels, or merge code.

| Trigger Type | Event | Agent Behavior | Latency |
| :--- | :--- | :--- | :--- |
| CRON | Clock wakes agent at 09:00 | Posts daily report in #cuga-news | N/A |
| PUSH | GitHub sends webhook for a star | Posts one line in the feed | Less than 30 minutes |
| POLL | 1.5-second check for changes | Posts new issues to the feed | Less than 30 minutes |

For user interactions, a check with no change completes in under 2 seconds. A difficult question can take several minutes, while a feed post takes about 1 minute. When waiting for a result, the agent makes no model calls. In the #ask-cuga channel, the bot replies "On it" immediately to a maintainer's question. Since yesterday, contributors opened six pull requests and eight issues, with all new issues appearing in the Discord feed within 30 minutes. As of Friday at 09:00, three pull requests in cuga-agent were awaiting review.

#IBM #AIagents #OpenSource #DevTools

---

*Source: [Agents That Wake Up: How CUGA Listens, Acts and Reports Back](https://huggingface.co/blog/ibm-research/cuga-agents-that-wake-up)*
