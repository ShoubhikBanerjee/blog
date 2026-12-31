---
title: "Samsung Account SRE expands AIOps system to execute operations"
slug: "samsung-account-sre-expands-aiops-system-to-execute-operations"
description: "Samsung Account, which connects approximately 2.1 billion users worldwide to Samsung devices and services, has expanded its multiagent AIOps system to plan and execute approved operations, following..."
date: 2026-12-31T22:07:16+05:30
tags: [AIOps, AIagents, SRE, AmazonBedrock, SamsungAccount]
categories: ["AI", "AI Agents", "Site Reliability Engineering", "Cloud Infrastructure", "Generative AI"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/23/ML-21966-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Samsung Account SRE expands AIOps system to execute operations

Samsung Account, which connects approximately 2.1 billion users worldwide to Samsung devices and services, has expanded its multiagent AIOps system to plan and execute approved operations, following an initial deployment for read-only analysis. This system, built on Amazon Bedrock AgentCore, supports the site reliability engineering team in operating the service continuously.

## 🧩 How it works

The SRE team manages microservices across multiple AWS Regions and accounts. The AIOps system coordinates specialized agents in a hierarchy to support incident analysis, change tracking, security reviews, cost optimization, and routine operational tasks.

Responsibility in the system passes between people and agents at defined points. When an operator selects a new task and submits a request, the `task-planner` agent prepares a plan. After the operator reviews and approves it, the `task-executor` coordinates execution. Throughout this process, people retain control over changes to the production environment.

## 🎛️ Interfaces

Operators interact with the system through two channels that feed into the same Orchestrator:

*   **Slack:** Provides a natural language interface for asking questions and responding to urgent issues away from the main console. Alerts and SRE requests for analysis arrive through this channel.
*   **Web Console:** Supports conversational interaction alongside dedicated views and functions for a wider range of operational work. SRE requests for tasks arrive through this channel.

The web console organizes its interface with eight tabs across the top. The center displays the selected dashboard, list, or detail view, while a persistent chat panel on the right allows operators to ask questions or request tasks in natural language.

## ⚙️ Key details

The web console provides several representative views:

| Tab | Function |
| :--- | :--- |
| **MAIN** | Provides an overview of the system, including architecture, agent status, conversation history, traces, and guardrail detection. The dashboard groups token usage, input/output ratio, success rate, calls by domain, and response-time distribution. |
| **AGENTS** | Displays the role, evaluation metrics, and usage examples for a selected domain agent. Evaluation metrics are selected dynamically for the work the agent performs rather than applying a fixed set. |
| **BLACKBOARD** | Shows the full lifecycle of an operator request: request, planning, plan review, approval, execution, result approval, and completion. |
| **TRACE TRAIL** | Provides detailed tracing for individual requests. |

Within the AGENTS tab, evaluation metrics vary by role. For agents that choose among several tools, metrics assess whether they use necessary tools appropriately and maintain consistent reasoning. For example, the DB DynamoDB Monitor page describes an agent that analyzes DynamoDB alarms. Its evaluation displays an overall pass, Tool Coverage of 80%, Tool Selection of 1.00, Tool Parameter of 1.00, and Coherence of 0.92.

A snapshot of the MAIN dashboard displayed the following values: 26 active agents, 694 calls today, 10.2 million tokens, a 100% average success rate, and a 20.5-second average response time. These are dashboard snapshot values, not comparative business outcomes.

## 💡 Why it matters

Large language models are nondeterministic; even after 10,000 successful responses, one incorrect action can cause a serious production incident. While people can review an analysis before acting, an erroneous change may be difficult or impossible to reverse.

The system addresses these requirements through a multi-Region active-active architecture that provides high availability and reliability for users around the world. This architecture allows applications and solutions built on different technology stacks to coexist as new technologies are introduced.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/23/ML-21966-part2-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/23/ML-21966-part2-2.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/23/ML-21966-part2-3.png)

#AIOps #AIagents #SRE #AmazonBedrock #SamsungAccount

---

*Source: [Samsung Account AIOps: Practical use cases and expanding autonomy with Amazon Bedrock AgentCore | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-practical-use-cases-and-expanding-autonomy-with-amazon-bedrock-agentcore/)*
*Source: [Samsung Account AIOps: Multiagent operations automation journey with Amazon Bedrock AgentCore | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/)*
