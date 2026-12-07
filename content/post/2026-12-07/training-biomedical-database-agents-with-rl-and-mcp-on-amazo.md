---
title: "Training Biomedical Database Agents with RL and MCP on Amazon Bedrock"
slug: "training-biomedical-database-agents-with-rl-and-mcp-on-amazon-bedrock"
description: "AWS has demonstrated how to train specialized biomedical database agents using reinforcement learning (RL) and deploy them as Model Context Protocol (MCP) tools via Amazon Bedrock AgentCore,..."
date: 2026-12-07T22:12:04+05:30
tags: [AmazonBedrock, MCP, ReinforcementLearning, BiomedicalAI, Strands]
categories: ["AI", "AI Agents", "Machine Learning", "Healthcare AI", "Cloud Infrastructure"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/03/ML-22448-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# Training Biomedical Database Agents with RL and MCP on Amazon Bedrock

AWS has demonstrated how to train specialized biomedical database agents using reinforcement learning (RL) and deploy them as Model Context Protocol (MCP) tools via Amazon Bedrock AgentCore, improving accuracy for complex query tasks.

## 🔍 Overview
In this post, we show how we trained two specialized biomedical database agents with reinforcement learning and made them available to any agent as MCP tools. We explored this pattern with two biomedical database agents on tasks from Biomni. One agent queries Open Targets and the other queries GWAS Catalog. The main agent submits a complete database task in natural language and receives an answer with supporting evidence.

## 🧩 How it works
To execute these training runs, we implement each database agent with Strands and run it in an isolated AgentCore runtime session. Both models start from Qwen3.6-27B and use reinforcement learning with Group Relative Policy Optimization (GRPO) and Low-Rank Adaptation (LoRA) adapters. The outcome reward is 1 when the completed answer matches a supplied reference answer and 0 otherwise.

Each database agent handles query construction, follow-up retrieval, and stopping. Its responsibilities include identifier grounding, query execution, error recovery, and stopping. The agent uses the database schema to construct queries, inspects the results, and decides whether to refine the query, retrieve more evidence, or finish.

To provide stable infrastructure for training and evaluation, we host a fixed Open Targets release on Amazon Elastic Compute Cloud (Amazon EC2) and use DuckDB to query a versioned GWAS Catalog snapshot stored in Amazon Simple Storage Service (Amazon S3). Fixed versions prevent database updates from changing the available evidence while reference answers remain unchanged. Hosting these resources ourselves also avoids public API rate limits during parallel rollouts, keeping throttling failures from interfering with training rewards and evaluation results.

## ⚙️ Key details
The implementation is available in the AgentCore RL Toolkit (ART) and AgentCore runtime, a capability of Amazon Bedrock AgentCore. We exposed the trained agents as MCP tools so teams can plug them into their existing agents.

- **Open Targets Agent**: Queries through GraphQL. Training combines 497 gene tasks and 148 variant tasks, with variant tasks upsampled to balance the two families across 994 training rows.
- **GWAS Agent**: Queries through SQL. Training uses 370 tasks.
- **Performance**: Across 138 evaluation questions, reinforcement learning improved the database agents' accuracy from 47.8 percent to 73.2 percent.
- **Integration**: In a separate integration comparison, Codex with GPT Astra achieved 73.9 percent accuracy using the trained agents through MCP, compared with 71.7 percent using raw database tools directly. Delegating database tasks to the trained agents also reduced Astra token usage by 75 percent.

To train and evaluate these agents, we adapted tasks from the open source Biomni Eval1 benchmark, auditing and clarifying the source questions while preserving their original reference answers. For example, we added variant identifiers to ambiguous GWAS questions and specified when Open Targets gene tasks should prioritize clinical and known-drug evidence over genetic evidence.

## 🚀 Availability
The implementation is available in ART’s Strands biomedical database agent example. It includes the agent code, database integrations, training recipe, and MCP deployment guide.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/03/ML-22448-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/03/ML-22448-4.png)

#AmazonBedrock #MCP #ReinforcementLearning #BiomedicalAI #Strands

---

*Source: [Optimize biomedical database agents on AgentCore with reinforcement learning | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/optimize-biomedical-database-agents-on-agentcore-with-reinforcement-learning/)*
