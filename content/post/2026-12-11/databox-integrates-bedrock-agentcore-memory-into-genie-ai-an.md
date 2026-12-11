---
title: "Databox integrates Bedrock AgentCore Memory into Genie AI Analyst"
slug: "databox-integrates-bedrock-agentcore-memory-into-genie-ai-analyst"
description: "Databox has rebuilt its Genie AI analyst as part of a September relaunch as an agentic analytics platform, integrating Amazon Bedrock AgentCore Memory to provide long-term memory capabilities. This..."
date: 2026-12-11T22:18:39+05:30
tags: [Databox, AmazonBedrock, AgentCoreMemory, LangGraph, AIAnalytics]
categories: ["AI", "AI Agents", "Cloud Computing", "Data Analytics"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/09/ML-22126-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Databox integrates Bedrock AgentCore Memory into Genie AI Analyst

Databox has rebuilt its Genie AI analyst as part of a September relaunch as an agentic analytics platform, integrating Amazon Bedrock AgentCore Memory to provide long-term memory capabilities. This update allows users to ask questions about their data in plain language and receive accurate answers in seconds, supported by a system that connects over 20,000 teams to more than 130 data sources, including Salesforce, HubSpot, and Google Analytics.

## 🧩 How it works

When a user asks a question, the Databox app backend on Amazon Elastic Kubernetes Service (Amazon EKS) starts a Genie agent run on LangGraph Platform. The AI analyst runs on a LangGraph-based agent service that treats the rest of the platform as its backend. During the run, the agent loads the user’s memory from Amazon Bedrock AgentCore Memory, searches help-center content in Amazon Bedrock Knowledge Bases, and calls Claude through the Anthropic API for reasoning.

Genie does not wait for the model to decide to look something up. Once per turn, before the agent starts, it loads two kinds of memory in parallel, alongside what the platform already knows about the user’s workspace:

*   **Preferences:** A semantic search returns up to 20 of the user’s stable preferences and recurring interests, filtered by a relevance floor. These preferences fall into five Databox-specific categories and include durable facts such as the metrics they track and the format they like for answers.
*   **Conversation summaries:** Summaries of the user’s 10 most recent chats.

Both memory types use the built-in strategies in AgentCore Memory with Databox’s own extraction instructions. Memory loads before the agent starts, goes into every main-agent model call during the turn, and the turn is recorded afterward.

## ⚙️ Key details

The small AI team at Databox had one hard requirement: long-term memory had to fit into the existing agent without a rewrite. A self-hosted store would have meant building memory inspection, per-user deletion, and admin tooling from scratch. In contrast, AgentCore Memory came with governance, user-initiated deletion, and observability built in, with no new infrastructure to run. Users can review and delete their saved memories from settings at any time.

| Component | Function |
| :--- | :--- |
| **Amazon Bedrock AgentCore Memory** | Stores and loads long-term user memory and conversation summaries |
| **Amazon Bedrock Knowledge Bases** | Searches help-center content |
| **LangGraph Platform** | Runs the Genie agent service |
| **Claude (Anthropic API)** | Performs reasoning for the AI analyst |

The analytical query engine ensures that the math runs through the engine, not a language model, so the same question returns the same numbers no matter who asks it.

## 🚀 Availability

AgentCore Memory, Knowledge Bases, and the app backend all run in Databox’s AWS environment in the US East (N. Virginia) Region (us-east-1).

#Databox #AmazonBedrock #AgentCoreMemory #LangGraph #AIAnalytics

---

*Source: [How Databox built personalization into Genie with Amazon Bedrock AgentCore Memory | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/how-databox-built-personalization-into-genie-with-amazon-bedrock-agentcore-memory/)*
