---
title: "Amazon Bedrock AgentCore Adds Continuous Insights for Failure Pattern Tracking"
slug: "amazon-bedrock-agentcore-adds-continuous-insights-for-failure-pattern-tracking"
description: "Today Amazon announced **Continuous Insights**, a new capability in Amazon Bedrock AgentCore optimization that turns individual failures into clear patterns and keeps the whole flow within AWS."
date: 2026-12-11T22:18:39+05:30
tags: [AWS, Bedrock, AI, AgentCore, ContinuousInsights]
categories: ["AI", "Machine Learning", "AI Agents", "Cloud Computing"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/03/ML-22429-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon Bedrock AgentCore Adds Continuous Insights for Failure Pattern Tracking

Today Amazon announced **Continuous Insights**, a new capability in Amazon Bedrock AgentCore optimization that turns individual failures into clear patterns and keeps the whole flow within AWS.

## 🔍 Overview
- Continuous Insights helps you track recurring problems over time (Figure 1, Continuous insights).
- It creates a set of insights from your initial evaluated sessions and updates them as new sessions arrive.
- New failures are added to matching existing insights; sufficiently different failures form new insights (Figure 2).

## 🧩 How it works
1. **Initial run** – Runs once per agent to generate a starting list of failure insights (Figure 2).
2. **Group failures** – After the first batch of sessions, failures are grouped by *what went wrong*, not by exact wording. Example: different 503 errors are grouped under the insight “Hotel Inventory Partner Timeout”.
3. **Match to insights** – Each new failure is compared to existing insights. If it matches, it is added to that insight and the affected‑session count is updated.
4. **Unassigned pool** – Failures that don’t fit any insight wait in a pool of unassigned failures (Figure 2, step: New failures wait).
5. **Discover new types** – When similar unassigned failures recur, Continuous Insights checks whether they represent a new pattern. If so, a new insight with its own permanent ID, short name, and description is created.
6. **Catalog update** – After each evaluation run, each insight shows the number of affected sessions, the last‑seen timestamp, and recent sample sessions.

## ⚙️ Key details
- Runs in the background on sessions evaluated with the built‑in **Failure Analysis** evaluator; no scheduling or reruns required.
- Each insight keeps a consistent name and ID, includes root causes, suggested fixes, and sample sessions.
- You can track how often a problem occurs across releases, spot emerging issues, and see whether a fix reduces the targeted failure.
- The catalog reflects active failure modes and updates automatically as sessions are evaluated.

## 🚀 Availability
- Add the **Failure Analysis** evaluator to your agent’s online evaluation configuration.
- Enable the **Agent Insight Store** once for your account and Region with the `UpdateAgentInsightStore` API and `enablementStatus` set to `t`.

*Continuous Insights turns raw trace data into actionable failure patterns without leaving AWS.*

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/03/ML-22429-1-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/03/ML-22429-2-1.gif)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/09/22429-3.png)

#AWS #Bedrock #AI #AgentCore #ContinuousInsights

---

*Source: [Track agent failures with continuous insights in Amazon Bedrock AgentCore | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/track-agent-failures-with-continuous-insights-in-amazon-bedrock-agentcore/)*
