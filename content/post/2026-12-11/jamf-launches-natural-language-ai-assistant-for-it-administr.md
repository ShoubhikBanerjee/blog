---
title: "Jamf launches natural language AI assistant for IT administrators"
slug: "jamf-launches-natural-language-ai-assistant-for-it-administrators"
description: "Jamf has made its natural language AI assistant generally available to its customer base. Built on AWS serverless infrastructure and Amazon Bedrock, the assistant allows IT administrators to query..."
date: 2026-12-11T06:13:09+05:30
tags: [Jamf, AWS, AIAgents, ITManagement, AmazonBedrock]
categories: ["AI", "AI Agents", "Cloud Infrastructure", "Enterprise IT", "Machine Learning"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/24/ML-21997-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# Jamf launches natural language AI assistant for IT administrators

Jamf has made its natural language AI assistant generally available to its customer base. Built on AWS serverless infrastructure and Amazon Bedrock, the assistant allows IT administrators to query their Jamf environments in plain language, collapsing hours of manual investigation into a single interaction. Internal data indicates that weekly usage has grown approximately 3x since general availability.

## 🧩 How it works
The assistant operates within the Jamf Pro, Jamf Protect, Elevate, or Jamf Account interfaces. When an IT administrator asks a question, the request passes through Jamf’s API gateway layer, where a dedicated authorizer validates the caller’s token and identifies their organization and tenant. 

- **Orchestration**: The system uses the Strands Agents SDK for orchestration. 
- **Inference**: Amazon Bedrock (specifically Anthropic’s Claude) handles inference, with Application Inference Profiles keeping conversational and tool-execution models on separate cost and throughput tracks.
- **Query Translation**: Sub-agents translate natural language requests into GraphQL (for Jamf Protect) or RSQL (for Jamf Pro).
- **Summarization**: A third sub-agent condenses large API responses.
- **Execution**: Tools make read-only calls to the customer’s Jamf APIs, running under the user’s own session and permissions to respect access controls.

For knowledge-based questions, the assistant utilizes a Retrieval Augmented Generation (RAG) pipeline over the Model Context Protocol (MCP), drawing on Jamf documentation indexed with pgvector on Amazon RDS for PostgreSQL.

## ⚙️ Key details
The architecture evolved from a custom orchestration layer on AWS Lambda into a managed agent stack running across multiple AWS Regions with multi-tenant data isolation. 

- **Security**: Amazon Bedrock Guardrails detect prompt injection in user input and harmful content in inputs and outputs.
- **Data Storage**: Amazon DynamoDB holds conversation state in a single-table, multi-tenant design. Data is retained on a rolling 30-day basis and then automatically deleted.
- **Observability**: OpenTelemetry exports traces to AWS X-Ray, while Amazon CloudWatch, Amazon Simple Notification Service (Amazon SNS), and Amazon CloudWatch Application Signals provide metrics, alerting, and service level objectives (SLOs).

## 🚀 Availability
The assistant is currently generally available across Jamf’s customer base. The stack runs independently in the following Regions:

- US East (N. Virginia)
- Europe (Frankfurt)
- Asia Pacific (Tokyo)

Stored data is not replicated across Regions. Availability of Amazon Bedrock AgentCore and Amazon Bedrock may vary by Region.

#Jamf #AWS #AIAgents #ITManagement #AmazonBedrock

---

*Source: [How Jamf built an agentic AI assistant with Amazon Bedrock AgentCore | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/how-jamf-built-an-agentic-ai-assistant-with-amazon-bedrock-agentcore/)*
*Source: [From approval to enforcement: How Hyland and AWS built AI agent governance with AgentCore | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/from-approval-to-enforcement-how-hyland-and-aws-built-ai-agent-governance-with-agentcore/)*
