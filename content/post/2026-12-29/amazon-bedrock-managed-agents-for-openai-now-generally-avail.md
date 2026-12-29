---
title: "Amazon Bedrock Managed Agents for OpenAI now generally available"
slug: "amazon-bedrock-managed-agents-for-openai-now-generally-available"
description: "Amazon Bedrock Managed Agents for OpenAI (BMA) is a managed offering that allows developers to build and run stateful, long-running agents using OpenAI models on Amazon Bedrock. This update provides..."
date: 2026-12-29T12:07:14+05:30
tags: [AmazonBedrock, OpenAI, AIagents, ManagedAgents, Codex]
categories: ["AI", "Machine Learning", "AI Agents", "Cloud Computing", "Security"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/23/ML-22647-featured-image-1-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon Bedrock Managed Agents for OpenAI now generally available

Amazon Bedrock Managed Agents for OpenAI (BMA) is a managed offering that allows developers to build and run stateful, long-running agents using OpenAI models on Amazon Bedrock. This update provides a managed agent loop, running OpenAI’s Codex harness, so that inference and session state remain on Amazon Bedrock while tool execution stays on compute controlled by the customer.

## 🔍 Overview

BMA addresses the challenge of agents running continuously for hours and touching real systems, a scenario where teams often find themselves rebuilding the same plumbing. With BMA, the agent loop is managed and run by AWS, allowing teams to keep control of their tools and data. The API follows OpenAI’s Agents API, enabling teams that already build with OpenAI to bring their existing patterns to Amazon Bedrock.

## 🧩 How it works

The service uses a representative example of an invoice that arrives 15% over its approved purchase order to illustrate the workflow. Each invoice gets its own session, and each message sent starts a turn. BMA performs the following functions within the managed loop:

* Calls the model, runs the tool or command requested, feeds the results back, and repeats until the turn is done.
* Keeps each conversation on the service so the agent carries context across turns, hours, or days.
* Condenses a growing history so long-running work fits within the model’s context window.
* Splits independent tasks among subagents that run in parallel, then combines their results.
* Routes tool calls to local MCP servers, the AgentCore gateway, or execution environments, and returns the result to the model.
* Discovers skill folders containing a SKILL.md file and applies them when a task calls for them.

A small process called the exec server (codex exec-server) connects the customer's environment to BMA using an outbound connection, meaning it does not require inbound ports. The agent can also call remote MCP tools through Amazon Bedrock AgentCore gateway, with or without an execution environment.

## ⚙️ Key details

Security and authorization are handled through standard AWS mechanisms rather than API keys. The following table outlines the key operational and security features:

| Feature | Description |
| :--- | :--- |
| Authorization | Requests are authorized with IAM and signed with AWS Signature Version 4 (SigV4). |
| Logging | Requests can be recorded in AWS CloudTrail. |
| Permissions | AWS Identity and Access Management (IAM) roles limit what the agent can reach. |
| Durable Sessions | Agents can pick up where they stopped, even days later. |
| Mid-turn Direction | The agent can take new direction without starting over. |

## 💡 Why it matters

BMA is useful for agents that make many tool calls over minutes or hours, such as investigating a codebase, processing documents, or reviewing contracts. It is the appropriate choice when teams want AWS to run the harness while maintaining control over their specific tools and data.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/23/ML-22647-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/23/ML-22647-2.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/23/ML-22647-3.png)

#AmazonBedrock #OpenAI #AIagents #ManagedAgents #Codex

---

*Source: [Introducing Amazon Bedrock Managed Agents for OpenAI (preview) | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/)*
