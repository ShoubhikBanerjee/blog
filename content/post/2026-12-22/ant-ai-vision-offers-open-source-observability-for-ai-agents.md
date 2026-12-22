---
title: "Ant AI Vision Offers Open-Source Observability for AI Agents"
slug: "ant-ai-vision-offers-open-source-observability-for-ai-agents"
description: "Ant AI Vision is an open-source, self-hosted platform for agent observability and diagnostics. It allows developers to trace sessions, model usage, and memory using OpenTelemetry."
date: 2026-12-22T18:09:56+05:30
tags: [AntAIVision, OpenSource, AIAgents, Observability, OpenTelemetry]
categories: ["AI", "AI Agents", "Developer Tools", "Observability", "Open Source"]
image: "https://avatars.githubusercontent.com/u/37703784?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Ant AI Vision Offers Open-Source Observability for AI Agents

Ant AI Vision is an open-source, self-hosted platform for agent observability and diagnostics. It allows developers to trace sessions, model usage, and memory using OpenTelemetry.

## 🔍 Overview
The platform helps users investigate why specific runs of a task behave differently. For example, if two runs of the same task both succeed but one takes significantly longer, users can pull up the traces side by side to identify what retried and where token usage increased. After making changes, developers can run the same checks on new traces to verify if the problem persists.

## 🧩 How it works
Users can send the platform to an agent like Codex or Claude Code, or integrate it with frameworks such as LangChain. The diagnostic process involves:
- Skimming the conversation and opening the trace for the specific turn under investigation.
- Focusing on subagent branches, failed tool calls, or model calls with high input token counts.
- Using the call tree to keep matching steps' parent paths visible.
- Saving frequently used filters for quick access.

## ⚙️ Key details
The interface supports filtering and sorting to analyze data efficiently:
- Filter by agent, time, duration, status, step count, or total tokens.
- Sort results by usage.
- Look up a trace by ID or search captured inputs and outputs where supported by the data source.

Cost analysis is integrated into the dashboard, allowing users to drill down to individual calls to check for retries, longer context, or changes in cache hits. Cost details indicate where prices came from and which usage they cover. With the model pricing beta feature, users can recalculate estimates for past runs using the prices in effect at the time without rerunning the agent. It is important to note that regular input, cached input, and output can have different rates, and any missing usage or pricing remains unknown. Estimates based on published model rates serve as a reference for subscriptions and coding plans; users should check their actual bill for the amount paid.

## 💡 Why it matters
In the built-in demo, both runs finish the task, but one may show a storage policy lookup time that differs, highlighting the need for detailed observability to catch subtle performance variations and cost drivers.

#AntAIVision #OpenSource #AIAgents #Observability #OpenTelemetry

---

*Source: [antgroup/ai-vision](https://github.com/antgroup/ai-vision)*
