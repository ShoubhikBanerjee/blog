---
title: "Amazon Bedrock AgentCore adds Guardrails to Dogwood Policy Authoring"
slug: "amazon-bedrock-agentcore-adds-guardrails-to-dogwood-policy-authoring"
description: "Amazon Bedrock AgentCore has expanded its Policy Authoring feature to integrate Amazon Bedrock Guardrails into the Dogwood governance framework. This update allows teams to express controls in..."
date: 2026-12-16T18:08:19+05:30
tags: [AmazonBedrock, AgentCore, Dogwood, Guardrails, AIGovernance]
categories: ["AI", "AI Agents", "Governance", "Amazon Web Services"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/15/ML-22466-featured-image-1-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon Bedrock AgentCore adds Guardrails to Dogwood Policy Authoring

Amazon Bedrock AgentCore has expanded its Policy Authoring feature to integrate Amazon Bedrock Guardrails into the Dogwood governance framework. This update allows teams to express controls in natural language, translating them into Dogwood policies that inspect inputs and outputs for supported model inference APIs and tool outputs.

## 🔍 Overview
The new capabilities extend the existing Policy Authoring tool, which already supports tool-input restrictions, temporal constraints, and semantic content checks. With this launch, users can now leverage Amazon Bedrock Guardrails to inspect content before it is processed or returned to an agent. The system enforces these policies at runtime using the Dogwood monitor.

## 🧩 How it works
Policy Authoring enables users to describe policies in natural language or provide a document containing a set of rules. The service translates these descriptions into reviewable Dogwood policies. Alongside the previous *permit* and *forbid* effects, four new effects are now supported for handling content inspected by Amazon Bedrock Guardrails. These effects are precisely represented in the Dogwood governance language.

## ⚙️ Key details
The four new effects determine how detected content is handled, including interrupting response streams, withholding outputs, or redacting sensitive information. The specific behaviors are outlined below:

| Effect | Behavior |
| :--- | :--- |
| **redactInput** | Masks detected sensitive information in a request before forwarding it. |
| **redactOutput** | Masks detected sensitive information in a response while allowing remaining content to be returned. |
| **suppressOutput** | Checks the complete response before releasing any content and withholds the entire response if non-permitted content is found. Available for sensitive information, content filtering, and prompt attack detection. |
| **interruptOutput** | Stops a response stream when non-permitted content is detected. Content already returned remains visible. Available for sensitive information, content filtering, and prompt attack detection. |

## 💡 Why it matters
This feature helps secure agentic applications by adding granular control over data flow. In a sample scenario involving a customer-servicing agent at a retail bank, the agent verifies callers, files disputes, and issues refunds using tools reached through AgentCore Gateway. The agent also uses model APIs to interpret conversations and prepare replies. By defining rules for the *BankingTools* target and *BankingModels* inference target, the system can manage free-text strings, identifiers, and Boolean values across various model families, such as Anthropic Claude, ensuring that sensitive data and prompt attacks are handled according to specified policies.

#AmazonBedrock #AgentCore #Dogwood #Guardrails #AIGovernance

---

*Source: [Introducing support for new effects with Amazon Bedrock Guardrails in Amazon Bedrock AgentCore Policy authoring | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/introducing-support-for-new-effects-with-amazon-bedrock-guardrails-in-amazon-bedrock-agentcore-policy-authoring/)*
