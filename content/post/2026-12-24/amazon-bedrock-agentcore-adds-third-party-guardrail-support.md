---
title: "Amazon Bedrock AgentCore adds third-party guardrail support"
slug: "amazon-bedrock-agentcore-adds-third-party-guardrail-support"
description: "At AWS re:Invent 2026, Amazon announced the general availability of third-party guardrails in policy for Amazon Bedrock AgentCore. This development allows organizations to apply security checks from..."
date: 2026-12-24T12:06:49+05:30
tags: [AmazonBedrock, AgentCore, Security, Guardrails, AWS]
categories: ["AI", "AI Agents", "Security", "Cloud Computing", "Developer Tools"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/21/ML-22430-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon Bedrock AgentCore adds third-party guardrail support

At AWS re:Invent 2026, Amazon announced the general availability of third-party guardrails in policy for Amazon Bedrock AgentCore. This development allows organizations to apply security checks from external providers to prompts, model responses, and tool interactions within their agent infrastructure.

## 🔍 Overview

Previously announced in June 2026 as part of the Amazon Bedrock AgentCore policy capability, this feature enables the integration of third-party guardrail providers. The core function is to make a consistent allow or deny decision before selected agent actions proceed, ensuring that security controls are applied uniformly across governed traffic.

## 🧩 How it works

When a request matches a policy, AgentCore sends the selected content to the configured provider. The provider performs detection and returns results, which the AgentCore policy engine evaluates against Cedar policies. Based on this evaluation, the engine allows the request, denies it, or suppresses or redacts the output.

*   **Consistent Enforcement:** AgentCore policy evaluates results from Amazon Bedrock Guardrails, third-party providers, and other policy conditions to make one consistent allow or deny decision.
*   **Fail-Safe Behavior:** If a provider cannot be reached, times out, rejects credentials, or returns an error, the request is denied.
*   **Flow:** Requests travel from the user or client app to the AgentCore gateway, then to the associated policy engine, and finally to the gateway target (such as an agent on AgentCore runtime) if allowed.

## ⚙️ Key details

Security teams can register providers using existing licenses and configure API credentials through AgentCore Identity. Each provider appears in policies under its own namespace. Teams can invoke individual detectors, define thresholds, or invoke a profile already managed on the provider console. 

Detection may be probabilistic, but enforcement is deterministic. Policy decisions are recorded in AgentCore Observability and Amazon CloudWatch, with metrics published to Amazon CloudWatch. In enforce mode with gateway tracing enabled, policy spans include authorization decisions, determining policies, policy engine mode, and total and per-provider guardrail latency.

## 🏢 Supported providers

At launch, the following five providers are supported, with additional support planned:

| Provider | Status |
| :--- | :--- |
| Check Point AI Guardrails | Available |
| Netskope AI Guardrails | Available |
| Rubrik Agent Cloud | Available |
| SentinelOne Prompt Security | Available |
| Zscaler AI Guard | Available |
| CrowdStrike | Pre-announced |

## 💡 Why it matters

This approach removes provider integration code from individual agents. Instead of each agent team integrating a security provider independently, the security team applies its existing provider profile once in AgentCore policy. This design helps prevent agents from changing policy decisions and allows security teams to maintain their tuned detector categories and profiles without re-creating them for each agent.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/21/ML-22430-1.png)

#AmazonBedrock #AgentCore #Security #Guardrails #AWS

---

*Source: [Bring third-party guardrails to your AI agents in Amazon Bedrock AgentCore | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/)*
