---
title: "AWS Announces Preview of Claude Managed Agents for Amazon Bedrock"
slug: "aws-announces-preview-of-claude-managed-agents-for-amazon-bedrock"
description: "On December 1st, AWS announced the preview of Claude Managed Agents for Amazon Bedrock. This update allows Amazon Bedrock customers to build and run long-running autonomous agents, with AWS operating..."
date: 2026-12-11T22:18:39+05:30
tags: [AWS, AmazonBedrock, Claude, AIAgents]
categories: ["AI", "Cloud Computing", "Artificial Intelligence", "AI Agents"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/10/ML-22350-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# AWS Announces Preview of Claude Managed Agents for Amazon Bedrock

On December 1st, AWS announced the preview of Claude Managed Agents for Amazon Bedrock. This update allows Amazon Bedrock customers to build and run long-running autonomous agents, with AWS operating the service and processing the data.

## 🔍 Overview
Teams that build agents typically write and run the agent loop, manage sandboxing infrastructure, and handle session state management. While a prototype often works fine, running it reliably in production is where this work grows. Every team building an agent writes much of this same code, none of it specific to what the agent does for the business, and it needs upkeep as models and tool needs change.

To address this, Anthropic built Claude Managed Agents to take over this layer and tuned it for Claude. Claude Managed Agents for Amazon Bedrock now provides that loop and infrastructure as a managed service on AWS, letting tools run in an environment you control using the AWS controls and services you already use.

## 🧩 How it works
While a single model call answers a single message, an agent works through a task in steps using tools such as running a command, reading a file, or calling an API. Because the model keeps no memory between calls, each call sends the whole conversation so far—including the task, every tool request, and every tool result.

The service manages the cycle of the agent loop:
1. Your application sends the Claude model a task.
2. The model decides the next step and asks for a tool.
3. The tool runs and returns its result to the model.
4. Steps 2 and 3 repeat as many times as the task needs.
5. The model returns the answer to your application.

This architecture is split into two zones:
* **Managed service on AWS**: Runs the agent loop, calls the Claude model, and keeps each conversation.
* **Your side (AWS account or machine you run)**: Holds your application and the tool runner that runs the agent’s tools.

## ⚙️ Key details
Claude Managed Agents for Amazon Bedrock manages the infrastructure so your team can focus on what the agent should do, which tools it gets, and what success looks like. Key capabilities and management features include:
* **Session Management**: AWS operates the agent loop and stores session history and memory until you delete them. The service keeps each session's state so your code sends messages and reads the agent’s progress.
* **Interaction Control**: You can steer or interrupt an agent while it runs, and prompt caching is built in.
* **Security and Access**: The agent runs inside your AWS account’s controls. AWS Identity and Access Management (IAM) decides who can use the sessions, and tool runners can connect through AWS PrivateLink.
* **Billing**: Model usage is billed directly through your AWS account.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/10/ML-22350-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/10/ML-22350-2.png)

#AWS #AmazonBedrock #Claude #AIAgents

---

*Source: [Introducing Claude Managed Agents for Amazon Bedrock (preview) | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/)*
