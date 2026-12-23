---
title: "Zuora improves AI agent incident recall with Qwen3.6-27B"
slug: "zuora-improves-ai-agent-incident-recall-with-qwen3-6-27b"
description: "Zuora updated its approach to building an AI agent for triaging telemetry anomalies by replacing the underlying model with an open-weight alternative and optimizing its performance without altering..."
date: 2026-12-23T06:12:31+05:30
tags: [AWS, AIAgents, AmazonBedrock, Zuora, Qwen3627B]
categories: ["AI", "AI Agents", "Machine Learning", "Cloud Computing", "Observability"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/21/ML-22462-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Zuora improves AI agent incident recall with Qwen3.6-27B

Zuora updated its approach to building an AI agent for triaging telemetry anomalies by replacing the underlying model with an open-weight alternative and optimizing its performance without altering the model provider's foundation.

## 🏗️ Overview
Zuora’s on-call engineers rely on an AI agent to help triage telemetry anomalies across thousands of customer tenants, making the agent’s incident recall a priority. The agent, named Ananta, is part of an internal multi-agent platform built by Zuora's Cloud and Customer Reliability Engineering team. Engineers interact with Ananta in Slack, where it routes requests to specialized sub-agents, including a Customer Reliability Engineering (CRE) agent that investigates service metric anomalies.

## ⚙️ Key Details
The process involved three primary steps to transition the agent from Claude Sonnet 4.5 to Qwen3.6-27B while maintaining or improving performance:

*   **Mock Environment:** Built a replayable environment from production traces to test the new model safely.
*   **AgentCore Optimization:** Used Amazon Bedrock AgentCore optimization recommendations to improve the agent’s system prompt from observability traces without training.
*   **Model Fine-Tuning:** Fine-tuned the Qwen3.6-27B model with multi-turn reinforcement learning (RL) in Amazon SageMaker AI.

The agent handles 80–100 alerts per day, with sessions typically comprising 6–9 turns and 20–30 tool calls. It has read-only access to telemetry and returns one of four fixed verdicts: P2, P3, P4, or no incident.

| Metric | Base Qwen3.6-27B | Optimized & Fine-Tuned |
| :--- | :--- | :--- |
| Offline P2 Recall | 55.6% | 95.7% |
| Online P2 Recall | 45.3% | 93.3% |

## 🧩 How It Works
Because Zuora's telemetry database changes every minute, the team created a snapshot of the CRE agent’s environment and database for each production session. This allowed them to replay past sessions offline using a real SQL engine on frozen tenant data, ensuring that new but valid SQL queries returned results consistent with production traces. When replaying approximately 6,000 production sessions with Sonnet 4.5, this mock environment preserved about 85% of the production agent’s P2 incident patterns.

To test the Qwen3.6-27B model safely, Zuora deployed a shadow agent on the AgentCore runtime. This agent received each production request alongside the production agent, with traces sent to AgentCore observability, but its verdicts did not reach on-call engineers. The P2 recall rate was measured as the fraction of the Sonnet 4.5 production agent’s P2 incidents that the shadow agent flagged as P2, P3, or P4.

## 🔒 Data and Security
Zuora’s data remained within its AWS data boundary. The data was not shared with the model provider or used to train foundation models.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/21/ML-22462-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/21/ML-22462-2.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/21/ML-22462-3.png)

#AWS #AIAgents #AmazonBedrock #Zuora #Qwen3.6-27B

---

*Source: [Zuora closes the agent optimization loop: Turning production traces for agentic RL with Amazon Bedrock AgentCore and Amazon SageMaker AI | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/zuora-closes-the-agent-optimization-loop-turning-production-traces-for-agentic-rl-with-amazon-bedrock-agentcore-and-amazon-sagemaker-ai/)*
*Source: [Author Dogwood policies in your coding agent for Amazon Bedrock AgentCore | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/author-dogwood-policies-in-your-coding-agent-for-amazon-bedrock-agentcore/)*
*Source: [Introducing migrating-evaluators-to-agentcore skill: Automated migration of custom evaluators to Amazon Bedrock AgentCore | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore/)*
