---
title: "Amazon Bedrock AgentCore payments expands to support agentic commerce checkout"
slug: "amazon-bedrock-agentcore-payments-expands-to-support-agentic-commerce-checkout"
description: "Amazon Bedrock AgentCore payments has been expanded to support agentic commerce, allowing merchants and developers to add payment capabilities to AI agents. The update enables shopping agents to..."
date: 2026-12-10T06:09:58+05:30
tags: [AmazonBedrock, AgenticCommerce, AIPayments, AWS, Checkout]
categories: ["AI", "AI Agents", "Payments", "Cloud Computing", "E-commerce"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/08/ML-22380-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon Bedrock AgentCore payments expands to support agentic commerce checkout

Amazon Bedrock AgentCore payments has been expanded to support agentic commerce, allowing merchants and developers to add payment capabilities to AI agents. The update enables shopping agents to complete purchases within a conversation using supported payment service providers and wallets.

## 🔍 Overview
AgentCore payments bridges the gap from discovery to checkout, enabling agents to close the loop by adding payments directly within the agentic experience. Previously generally available in August for agents that pay for APIs, Model Context Protocol (MCP) servers, and content, the service now extends to merchants, software companies, and their partners building shopping agents.

Key context for this expansion includes:
- Approximately 70 percent of online carts are abandoned before purchase, and extra checkout steps contribute to this.
- Forrester expects one in three commerce service providers to launch agentic commerce platforms in 2027.
- The service supports Stripe, PayPal, and Amazon Pay at launch, allowing shoppers to use familiar payment methods.

## 🧩 How it works
The flow for agentic commerce involves distinct components to ensure security and reliability:
- **Agent Cart Creation**: The AI agent builds the cart.
- **Payment Intent**: When the buyer is ready to check out, the agent’s checkout tool creates a payment intent from the catalog. This tool is developer code, not the model, and returns only the intent ID and status to the agent.
- **Buyer Approval**: A widget hosted by AgentCore displays the merchant, total, and item count. AgentCore payments signs the approval before a payment can start.
- **Secure Payment**: Buyers enter card details in the payment provider’s hosted form or sign in to wallets like Amazon Pay. These details do not pass through the agent.
- **Execution**: The backend completes the purchase. The agent confirms the order in the same thread.

Payment capture timing is configurable:
- **At checkout**: The merchant charges immediately after shopper approval.
- **As items ship**: The shopper approves the full order once, and the merchant charges upon shipment (suitable for split shipments or pre-orders).
- **Pre-approved amount**: The shopper pre-approves purchases up to a set amount for later completion without new consent (available with Stripe at launch). AgentCore payments rejects any charge exceeding the approved amount.

## ⚙️ Key details
AgentCore payments addresses the complexity of integrating payment service providers by offering a managed solution with specific trust and security controls:
- **Credential Management**: Payment provider credentials are stored in AgentCore Identity, backed by AWS Secrets Manager. This ensures keys do not pass through the agent, protecting against prompt injection.
- **Unified API**: A scalable, unified API with plug-and-play credentials works across Stripe, PayPal, and Amazon Pay.
- **Least-Privilege Access**: Isolated least-privilege access exists between the merchant agent and the checkout backend. Each agent has its own identity and works only with a reference to the purchase.
- **Observability**: The service provides observability across Amazon Bedrock AgentCore, including logging, monitoring dashboards, and auditability to trace agent actions end-to-end.
- **Policy Controls**: Merchants can use AgentCore Policy to add rules that check each call the agent makes to its tools through AgentCore Gateway, such as blocking checkout for carts above a set amount.

| Component | Function |
| :--- | :--- |
| AgentCore Identity | Stores payment provider credentials securely |
| AgentCore Payments | Signs buyer approval and manages payment intents |
| AgentCore Policy | Enforces rules on agent tool calls via Gateway |
| AgentCore Gateway | Checks agent calls to tools against merchant-defined rules |

## 🚀 Availability
AgentCore payments is now generally available for agentic commerce. Developers can integrate the service into their agent workflows on any surface, with the agent and checkout running in their own environment or on AWS. Integration is available through the AgentCore Python SDK, CLI, or console. Merchants retain their existing payment relationships and merchant of record arrangements.

## 💡 Why it matters
The expansion provides developers with a managed solution to support agentic checkout without building complex custom authentication flows, key rotation, and bespoke orchestration logic for retries and idempotency. By handling credential storage, buyer approval hosting, and provider-specific payment flows natively, AgentCore payments allows builders to focus on the agent experience while ensuring every charge is approved by the shopper, kept within set limits, and backed by a signed record.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/08/ML-22380-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/08/ML-22380-2.png)

#AmazonBedrock #AgenticCommerce #AIPayments #AWS #Checkout

---

*Source: [Enable safe agentic payments through your agent with AgentCore payments | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/enable-safe-agentic-payments-through-your-agent-with-agentcore-payments/)*
*Source: [AgentCore payments now supports agentic commerce, with Stripe, PayPal and Amazon Pay | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/agentcore-payments-now-supports-agentic-commerce-with-stripe-paypal-and-amazon-pay/)*
