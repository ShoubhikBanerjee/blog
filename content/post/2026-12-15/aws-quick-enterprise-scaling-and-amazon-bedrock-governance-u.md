---
title: "AWS Quick Enterprise Scaling and Amazon Bedrock Governance Updates"
slug: "aws-quick-enterprise-scaling-and-amazon-bedrock-governance-updates"
description: "AWS Quick, an AI workspace connecting to existing tools and data, is moving from limited pilots to enterprise-scale production deployments, with new governance and cost-control features available in..."
date: 2026-12-15T18:07:40+05:30
tags: [AWS, AmazonBedrock, AIgovernance, AgenticAI, EnterpriseAI]
categories: ["AI", "Machine Learning", "Cloud Computing", "AI Agents", "Security"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/10/ML-22548-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# AWS Quick Enterprise Scaling and Amazon Bedrock Governance Updates

AWS Quick, an AI workspace connecting to existing tools and data, is moving from limited pilots to enterprise-scale production deployments, with new governance and cost-control features available in Amazon Bedrock.

## 🏢 From Pilot to Production
The transition from a pilot, which typically involves a few use cases and a small user group, to production represents more than just an increase in users. 

- **DXC Technology** scaled Quick to 115,000 employees across 70 countries.
- At AWS re:Invent 2026, DXC shared in session BIZ112 that the rollout required significant non-technical changes, such as adding AI advisors to prevent a central AI council from slowing new use cases.
- The organization prioritized "AI fluency" over mere adoption, dedicating employee time to learn and identify "AI moments" in their daily workflows.
- The core lesson from the deployment was that scaling Quick was primarily a mindset shift rather than a technology shift.

## 🛡️ Governance and Security
Enterprise security and governance are critical from day one. According to the HyperFRAME Research Lens: State of the Enterprise AI Stack 1H 2026, 63% of 544 surveyed enterprises rated security a very significant challenge to scaling their AI stack.

Governance in production begins with irreversible setup choices:
- **Identity Method**: The identity method, such as AWS IAM Identity Center, cannot be changed after the Quick account is created.
- **Home AWS Region**: This choice anchors sign-in and index capacity billing and should be selected deliberately.
- **Customer Managed Keys**: If using AWS KMS, register the key as the account default before creating any knowledge bases, spaces, agents, or chats. Quick sets one account-level key when data is first created, which cannot be changed later.

Administrators can also configure:
- Which AI, BI, and connector capabilities are enabled or disabled for specific accounts, roles, or users.
- Whether to enable "Restrict AI capabilities (Deny by Default)," keeping new features off until explicitly allowed.
- Content filters, denied topics, blocked words, and types of personal information.

## 💸 Cost Control and Routing
With 93% of organizations reporting they exceeded AI budgets and only 1 in 4 large companies knowing their true AI costs, new governance tools are available in Amazon Bedrock:

- **Amazon Bedrock Gateway**: Now in gated preview, this provides a central place to govern every AI request. Administrators can assign dollar budgets to specific users and groups; once a budget is reached, requests stop before reaching a model. All changes are recorded in AWS CloudTrail.
- **Smart Routing**: Also in gated preview, smart routing lowers inference costs by mixing model capabilities. Early results indicate comparable quality at 40-50% lower inference cost than always using the most capable model in the family.

## 📦 Open-Source Agentic Frameworks
A new MIT-0 licensed repository provides examples and reference architectures for building autonomous agents using popular frameworks on AWS services. These examples cover the agent stack including foundational models, orchestration, memory, tools, observability, and deployment patterns.

Key examples include:
- End-to-End Serverless Multi-Agent System using the A2A Protocol.
- Agent Memory for Insurance Domain.
- Multi-Agent Collaboration and Orchestration using LangGraph for Mistral Models.
- Observability and Evals for AI Agents using Langfuse.
- Build agentic systems with CrewAI and Amazon Bedrock.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/10/ML-22548-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/10/ML-22548-2.png)

![figure](https://d1.awsstatic.com/onedam/marketing-channels/website/aws/en_US/homepage/global-nav/ergo-2026.3b82bd12f23bb46cf893248dd513550fbde5285a.png)

#AWS #AmazonBedrock #AIgovernance #AgenticAI #EnterpriseAI

---

*Source: [From pilot to production: What it takes to deploy AWS Quick at enterprise scale | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/from-pilot-to-production-what-it-takes-to-deploy-aws-quick-at-enterprise-scale/)*
*Source: [re:Invent 2026 recap: control AI costs and govern agent fleets with Amazon Bedrock, AgentCore and Strands | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/reinvent-2026-recap-control-ai-costs-and-govern-agent-fleets-with-amazon-bedrock-agentcore-and-strands/)*
*Source: [aws-samples/sample-agentic-frameworks-on-aws](https://github.com/aws-samples/sample-agentic-frameworks-on-aws)*
