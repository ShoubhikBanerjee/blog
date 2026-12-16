---
title: "Amazon FinTech builds multi-agent workflow on Bedrock to accelerate bank account opening"
slug: "amazon-fintech-builds-multi-agent-workflow-on-bedrock-to-accelerate-bank-account-opening"
description: "Amazon Finance Technology (FinTech) designed and built a multi-agent workflow on Amazon Bedrock AgentCore to manage the lifecycle of bank accounts for its global legal entities. By deploying..."
date: 2026-12-16T22:11:09+05:30
tags: [Amazon, AIagents, BedrockAgentCore, FinTech, Banking]
categories: ["AI", "AI Agents", "Cloud Computing", "Financial Technology", "Workflow Automation"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/14/ML-22480-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon FinTech builds multi-agent workflow on Bedrock to accelerate bank account opening

Amazon Finance Technology (FinTech) designed and built a multi-agent workflow on Amazon Bedrock AgentCore to manage the lifecycle of bank accounts for its global legal entities. By deploying specialized agents with a human-in-the-loop structure, the system aims to reduce the manual workload and processing time associated with opening and modifying bank accounts.

## 🏦 The Problem
Amazon manages thousands of bank accounts across hundreds of banks for hundreds of legal entities. Traditionally, opening a new account required five to seven weeks for a new branch and entity, and three to four weeks for an existing one. The process was heavily manual and fragmented:

- **Document Retrieval:** Treasury teams had to log into multiple systems of record to retrieve over 20 documents required for a single opening request.
- **Manual Form Filling:** Each bank form had a unique layout, and teams manually filled out fields, often guessing which inputs were for the bank versus internal use.
- **Communication Silos:** Bank responses (approvals, rejections, requests) arrived via individual email boxes, leaving no central audit trail or way to track service level agreements (SLAs) across banks and countries.
- **Knowledge Dependency:** Turnaround times depended on specific individuals who knew where to find documents, as no single system owned the legal, tax, and bank documents.

## 🧩 Architecture
The new system uses an event-driven reconciliation loop to coordinate agents and track requests through consistent checkpoints: request review, document package preparation, bank verification, signature, bank submission, and final review. The architecture relies on the following components:

| Component | Function |
| :--- | :--- |
| **Amazon API Gateway & Lambda** | Validates incoming requests and publishes events to Amazon EventBridge. |
| **Amazon EventBridge** | Routes new requests to a workflow initiation function and runs the reconciler on a schedule. |
| **Amazon DynamoDB** | Stores workflow records and task items; streams task changes to a task router. |
| **Amazon SQS** | Holds dispatch-ready tasks, which are read by an invoker function. |
| **Amazon Bedrock AgentCore** | Hosts the specialized agents that reason with Anthropic Claude. |
| **Amazon Bedrock Guardrails** | Applied to agent reasoning to ensure safety and compliance. |

The workflow initiates by creating a planning task in DynamoDB. A planning agent creates the specific task items for the request. A task router places dispatch-ready tasks on SQS queues, where an invoker function starts the matching agent on the AgentCore runtime. Deterministic tasks, such as e-signature calls and bank submissions, run in dedicated Lambda functions.

## 🤖 Specialized Agents
The system introduces five specialized agents that handle varying tasks based on the specific bank and country:

- **Planning Agent:** Creates the task items for a new request.
- **Document Preparation Agent:** Prepares the document package.
- **Bank Correspondence Agent:** Reads bank replies and determines their meaning.
- **Bank Account System Agent:** Drafts updates to the bank account system of record.
- **Reconciliation:** A reconciler function reads results from tasks and decides whether a request moves to the next checkpoint, waits, or goes back. This function runs with a reserved concurrency of one to prevent race conditions.

Agents interact with tools through Amazon Bedrock AgentCore Gateway. These tools read bank knowledge (such as document checklists and templates) and write to the document store. The system communicates with banks via email, API, or agent-to-agent (A2A) communication.

## ⚙️ Human-in-the-Loop
To ensure control, the workflow maintains human oversight at critical stages. Treasury reviewers use an internal approval tool to authorize two key actions before they execute:

1. The final bank submission.
2. The update to the bank account system of record.

## 📉 Expected Impact
By automating the retrieval of documents, the reading of bank correspondence, and the coordination of forms, the workflow is expected to significantly cut Treasury’s processing time:

- **New branch and entity:** Reduced from 5–7 weeks to 2–3 weeks.
- **Existing branch and entity:** Reduced from 3–4 weeks to 1–2 weeks.

This shift moves the process from a knowledge-dependent, manual operation to a centralized, event-driven system with a clear audit trail.

#Amazon #AIagents #BedrockAgentCore #FinTech #Banking

---

*Source: [Build human-in-the-loop multi-agent workflows with Amazon Bedrock AgentCore | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/build-human-in-the-loop-multi-agent-workflows-with-amazon-bedrock-agentcore/)*
