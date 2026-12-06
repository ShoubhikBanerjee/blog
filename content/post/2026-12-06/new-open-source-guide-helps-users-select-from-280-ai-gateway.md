---
title: "New open-source guide helps users select from 280+ AI gateways"
slug: "new-open-source-guide-helps-users-select-from-280-ai-gateways"
description: "The release of a new open-source resource called 'Awesome AI Gateway' provides a comprehensive framework for selecting, understanding, and auditing over 280 AI gateways. The project is designed to..."
date: 2026-12-06T06:07:28+05:30
tags: [AIInfrastructure, GatewayManagement, OpenSource, CostOptimization, DevTools]
categories: ["AI", "AI Infrastructure", "Open Source Software", "Technical Documentation", "Cost Optimization"]
image: "https://avatars.githubusercontent.com/u/4251372?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New open-source guide helps users select from 280+ AI gateways

The release of a new open-source resource called "Awesome AI Gateway" provides a comprehensive framework for selecting, understanding, and auditing over 280 AI gateways. The project is designed to allow users to make data-driven decisions based on cost, security, and compliance, supported by reproducible benchmarks and daily refreshed evidence.

## ⚡ Project Structure
The guide is built to streamline the decision-making process, enabling users to pick a gateway in approximately ten seconds. It is maintained under a CC0 license and operates without vendor funding or affiliate links. The resource is available in both English and Simplified Chinese.

The core methodology involves a four-step process for users:
*   **Pick by requirement:** Identify needs regarding routing, cost, observability, compliance, supply-chain security, caching, Kubernetes, MCP/agents, and fidelity.
*   **Match trust tiers:** Align the gateway with your specific data sensitivity and trust requirements.
*   **Check evidence-based scores:** Review five-axis scores grounded in evidence.
*   **Model cost spread:** Consider the 25x difference in model costs (ranging from $0.12 to $3.01 for the same 100K-token report).

## 🧩 Core Components
The resource is structured around a decision tree covering 280+ gateways, including LiteLLM, OpenRouter, Portkey, Kong, Higress, new-api, and Bifrost. A 9-chapter handbook explains how these gateways function and how they fail. 

Key features of the guide include:
*   Reproducible benchmarks and dated evidence for every claim.
*   A clear definition of what data is excluded and why.
*   A focus on maintaining supply-chain security and verifying release signatures.
*   Open tools for testing and auditing selected gateways.

## ⚙️ Capability Coverage
The guide categorizes gateways and tools into specific capability areas to help users navigate the landscape. The following table summarizes the cross-cutting capabilities covered by the resource:

| Capability Area | Specific Focus |
| :--- | :--- |
| Cost Optimization | Cheapest multi-model access, minimum top-up, credit expiry, and verified free-tier limits |
| Deployment | Self-hosted open source, enterprise compliance, and cloud vendors |
| Advanced Features | Smart routing, prompt caching, and observability |
| Infrastructure | Kubernetes-native systems, inference infrastructure, and local desktop gateways |
| Agents & MCP | Dedicated gateways for Model Context Protocol and agent workflows |

## 💡 Practical Application
The creation of this guide was prompted by a practical financial issue where $788 was spent on a single day of AI coding. In that instance, a single flagship model accounted for 78% of the total cost because the user had defaulted to the most expensive option. 

The guide addresses this by providing:
*   10-second answers to common questions like "Which gateway should I use."
*   A data-retention matrix to determine who sees user prompts.
*   Companion tools to verify model and billing integrity.
*   Load, latency, and overhead tests, alongside availability probes and security guardrail testing.

#AIInfrastructure #GatewayManagement #OpenSource #CostOptimization #DevTools

---

*Source: [cuihuan/awesome-ai-gateway](https://github.com/cuihuan/awesome-ai-gateway)*
