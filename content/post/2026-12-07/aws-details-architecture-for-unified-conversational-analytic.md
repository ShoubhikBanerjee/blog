---
title: "AWS details architecture for unified conversational analytics agents"
slug: "aws-details-architecture-for-unified-conversational-analytics-agents"
description: "AWS Sales, Marketing, and Global Services teams have developed a unified architecture for conversational analytics agents that integrates with existing dashboards and governed datasets, addressing..."
date: 2026-12-07T22:12:04+05:30
tags: [AWS, AIAgents, MCP, AmazonBedrock, Analytics]
categories: ["AI", "AI Agents", "Data and Analytics", "Security and Identity", "Generative AI"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/23/ML-22240-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# AWS details architecture for unified conversational analytics agents

AWS Sales, Marketing, and Global Services teams have developed a unified architecture for conversational analytics agents that integrates with existing dashboards and governed datasets, addressing the gap where users previously had to know which dashboard held specific information and how to read it.

## 🔍 Overview
Most organizations hold the data they need in vetted dashboards and governed datasets. However, conversational AI assistants often launch as separate destinations, adding capabilities that dashboards lack but failing to unify the user experience. In AWS Sales, Marketing, and Global Services, the team observed this fragmentation and built an architecture to close the gap across dashboards, datasets, and agents. Over the past year, they built three conversational analytics agents: performance insights, customer insights, and text-to-SQL, which sat alongside hundreds of existing dashboards and governed datasets.

## 🧩 How it works
The architecture centers on AWS Quick as the interface where users ask questions, combining managed orchestration, UI, sign-in, and dashboard tools. It uses the Model Context Protocol (MCP) as an open standard for clients to discover and call many tools. Amazon Bedrock AgentCore Gateway serves as a single endpoint that securely routes these calls to multiple backends while keeping the user’s identity intact. This approach allows the system to choose between different validation methods, such as checking generated SQL against a parsed syntax tree, reasoning over relationships in a knowledge graph, or using a curated dashboard with a semantic model.

A key challenge addressed is data access control. Initially, each agent enforced data access in its own codebase, requiring a new access-control review for every new agent and widening the review surface with scope expansion. Since MCP does not define authorization, the fix was a shared identity layer that carries the caller’s verified identity to every backend, ensuring each one enforces access consistently. This layer also ensures that row-level security holds at every hop.

## ⚙️ Key details
* **Tool Integration:** Within months of implementation, the team was running 14 tools and connectors. This setup avoided the issue where users had to pick a tool before asking a question, which previously led to inconsistent answers for the same query.
* **Security and Identity:** The system uses a shared identity layer to carry user identity far enough that row-level security holds at every hop.
* **Shared Memory:** Amazon Bedrock AgentCore memory supports cross-agent knowledge sharing through three mechanisms:
  * **Hierarchical namespaces:** Logical paths that group related memories and control read/write access.
  * **Memory strategies:** Configurable pipelines that extract structured knowledge from raw conversations.
  * **Semantic retrieval:** Meaning-based search across the shared memory store.
* **Implementation Requirements:** The setup requires Python 3.10+ and boto3 >= 1.43.0. IAM permissions are split into control plane actions (such as `CreateMemory`) and data plane actions (such as `CreateEvent`).

## 💡 Why it matters
In business intelligence, an undetected error can cost more than latency. By unifying agents through a shared identity layer and managed orchestration, organizations can apply domain context consistently and reduce the risk of conflicting answers from different data sources. The architecture allows teams to leverage existing vetted workflows and datasets rather than building new AI agents as greenfield projects, ensuring that security reviews are streamlined and data access controls are consistent across the entire system.

#AWS #AIAgents #MCP #AmazonBedrock #Analytics

---

*Source: [Bring dashboards, datasets, and agents into one AWS Quick conversation | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/bring-dashboards-datasets-and-agents-into-one-aws-quick-conversation/)*
*Source: [Governed AI at scale: How CNX built Dwight on Amazon Bedrock | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/governed-ai-at-scale-how-cnx-built-dwight-on-amazon-bedrock/)*
*Source: [Cross-agent semantic memory with Amazon Bedrock AgentCore | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/cross-agent-semantic-memory-with-amazon-bedrock-agentcore/)*
