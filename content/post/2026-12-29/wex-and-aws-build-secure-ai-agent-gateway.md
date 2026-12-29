---
title: "WEX and AWS Build Secure AI Agent Gateway"
slug: "wex-and-aws-build-secure-ai-agent-gateway"
description: "WEX, a global leader in intelligent payment solutions, and AWS Professional Services have built a secure gateway for AI agents using Amazon Bedrock AgentCore. This gateway ensures that every call..."
date: 2026-12-29T06:11:37+05:30
tags: [AIAgents, AmazonBedrock, AgentCore, WEX, AWSProfessionalServices]
categories: ["AI", "AI Agents", "Cloud Computing", "Enterprise Solutions", "Security"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/24/ML-20428-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# WEX and AWS Build Secure AI Agent Gateway

WEX, a global leader in intelligent payment solutions, and AWS Professional Services have built a secure gateway for AI agents using Amazon Bedrock AgentCore. This gateway ensures that every call made by an AI agent carries an identity issued by Okta, the WEX enterprise identity provider, and runs with the person's own permissions.

## 🔍 Overview

- WEX needed a secure way to authenticate every caller, decide what it can do, obtain the right downstream credential, and record the result.
- The solution involves a shared Model Context Protocol (MCP) service built on Amazon Bedrock AgentCore.
- This service is used by nearly 6,500 team members and a growing number of AI agents.

## 🧩 How it works

- The WEX MCP Gateway on AgentCore gateway provides managed capabilities for the control point without operating its own MCP infrastructure.
- It includes custom JSON Web Token (JWT) authorization, so Okta is the single inbound trust anchor for people and agents.
- It supports flexible targets, including MCP servers, OpenAPI-described REST APIs, and private resources through Amazon VPC Lattice.

## ⚙️ Key details

- WEX adopted Amazon Bedrock early in its generative AI journey.
- Two internal assistants, ChatGTS and Finn, support technology operations and employee productivity.
- The solution involves two patterns: deterministic workflow and non-deterministic, multi-agent workflow with user identity propagation.

## 🚀 Availability

- The solution is available to all customers through AWS Agent Registry, a capability of Amazon Bedrock AgentCore and on-behalf-of token exchange in AgentCore identity.

## 💡 Why it matters

- The solution ensures that every call made by an AI agent can be traced back to a specific identity, which is crucial for security and compliance in regulated environments.
- It provides a central registry for agents and tools, and identity propagation to downstream systems.
- The solution showed that the hard problem was not any single agent but governed access to many systems under an identity a security team could trace.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/24/ML-20428-1-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/24/ML-20428-2-1.png)

#AIAgents #AmazonBedrock #AgentCore #WEX #AWSProfessionalServices

---

*Source: [How WEX built a shared, identity-aware MCP Gateway for people and agents with Amazon Bedrock AgentCore | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/how-wex-built-a-shared-identity-aware-mcp-gateway-for-people-and-agents-with-amazon-bedrock-agentcore/)*
