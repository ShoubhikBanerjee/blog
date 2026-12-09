---
title: "Strands Box adds AgentCore deployment capability at re:Invent 2026"
slug: "strands-box-adds-agentcore-deployment-capability-at-re-invent-2026"
description: "At re:Invent 2026, a new capability was announced for deploying Strands Box on Amazon Bedrock AgentCore runtime using the AgentCore CLI. This development builds on the initial developer preview of..."
date: 2026-12-09T12:07:43+05:30
tags: [StrandsBox, AgentCore, AIagents, Security, AmazonBedrock]
categories: ["AI", "AI Agents", "Cloud Computing", "Security", "Developer Tools"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/07/ML-22474-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# Strands Box adds AgentCore deployment capability at re:Invent 2026

At re:Invent 2026, a new capability was announced for deploying Strands Box on Amazon Bedrock AgentCore runtime using the AgentCore CLI. This development builds on the initial developer preview of Strands Box in October and its expansion to Linux in early November, which brought OS containment and fine-grained policies to agents on Amazon Bedrock AgentCore runtime, Amazon EKS, and other Linux hosts.

## 🧩 How it works

The architecture places the agent inside a Strands Box, which runs within its own runtime microVM. This setup ensures that outbound traffic goes through an Amazon Bedrock AgentCore gateway, which injects credentials outside the microVM so the agent does not hold the secrets for the tools it calls.

* **Isolation Layers:** Agents can be placed in a virtual private cloud (VPC) with no route to the internet, adding another network limit. AgentCore runtime provides a dedicated Firecracker microVM for every session, creating a hardware boundary with a small trusted computing base.
* **Policy Enforcement:** Strands Box operates at the kernel level, using the open-source governance language Dogwood to decide on every file path, command, HTTP request, and Model Context Protocol (MCP) tool call. The policy engine also has state awareness, allowing rules to block outbound email after an agent has read customer data.
* **Credential Management:** Tool credentials remain in the AgentCore identity and gateway, not in the microVM. The gateway adds the destination’s credential or signs requests with its own AWS IAM role before forwarding them.

## ⚙️ Key details

The workflow involves creating a project with the AgentCore CLI where the agent runs in a Box from the start, allowing local testing under the same Dogwood policy used in production. When a client invokes the agent, AgentCore runtime starts the microVM and Box relays the request. The agent calls destinations like Amazon Bedrock or GitHub, and Box’s egress proxy intercepts the request to determine permission based on the policy. Allowed requests are re-routed to the destination’s passthrough target on the AgentCore gateway and signed with the runtime’s role.

| Component | Function |
| :--- | :--- |
| Strands Box | Confines the agent with the kernel and enforces Dogwood policies for file, command, and network access. |
| AgentCore Gateway | Sits outside the microVM, holds tool credentials, and signs or injects credentials for requests. |
| Firecracker microVM | Provides a hardware boundary for each session with a small trusted computing base. |
| Dogwood | Open-source governance language for writing fine-grained policies for agents and their tools. |

## 💡 Why it matters

This deployment model addresses security concerns in multi-tenant cloud environments by pairing Strands Box with a dedicated microVM for each session, a recommendation from Marc Brooker. Because traffic leaving the microVM is encrypted, standard network controls cannot distinguish between permitted API calls and data exfiltration. Strands Box works at a higher layer to inspect and control this traffic, ensuring that agents operate within strict boundaries while retaining the ability to interact with external tools securely.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/07/ML-22474-1-2.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/07/ML-22474-3-2.jpg)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/07/ML-22474-5-2.jpg)

#StrandsBox #AgentCore #AIagents #Security #AmazonBedrock

---

*Source: [Deploy AI agents with layered, policy-governed isolation using Strands Box on Amazon Bedrock AgentCore runtime | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/deploy-ai-agents-with-layered-policy-governed-isolation-using-strands-box-on-amazon-bedrock-agentcore-runtime/)*
