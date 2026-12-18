---
title: "Build a single-region AWS data residency chatbot with Bedrock"
slug: "build-a-single-region-aws-data-residency-chatbot-with-bedrock"
description: "AWS published a walkthrough for building a natural language assistant that answers questions from a database while ensuring that prompt processing, model inference, and query execution remain within..."
date: 2026-12-18T18:32:31+05:30
tags: [AWS, AmazonBedrock, DataResidency, AIAgents, StrandsSDK]
categories: ["AI", "AI Agents", "Cloud Architecture", "Data Compliance", "Amazon Web Services"]
image: "https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/17/aws-security-blog-hero-1600x800-1-1260x630.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Build a single-region AWS data residency chatbot with Bedrock

## 🏠 Overview
AWS published a walkthrough for building a natural language assistant that answers questions from a database while ensuring that prompt processing, model inference, and query execution remain within a single AWS Region. The solution is designed for workloads where data residency requirements mandate that all processing steps occur in one specific location, such as the ap-south-1 (Mumbai) Region. The architecture relies on synthetic sample data and provides open-source code, deployment scripts, and data in a GitHub repository.

## 🧩 How it works
The system is built around an agent constructed with the open-source Strands Agents SDK, running on AWS Lambda. It integrates with two Amazon Bedrock AgentCore services: AgentCore Gateway, which exposes database query tools, and AgentCore Memory, which stores conversation history. The data flow involves several key components:
- The browser sends questions to an Amazon API Gateway REST API with a regional endpoint in ap-south-1.
- The agent sends the question and tool definitions to Amazon Bedrock in ap-south-1 using a base model ID.
- The agent calls the tool through AgentCore Gateway over Model Context Protocol (MCP), with requests signed using AWS Signature Version 4.
- The gateway invokes a Tool Lambda function located in private subnets with no internet route.
- The Tool Lambda function validates requests against an allowlist, reads read-only database credentials from AWS Secrets Manager via a VPC endpoint, and executes parameterized SELECT queries against Amazon Aurora PostgreSQL-Compatible Edition.
- Finally, the agent sends the results to Bedrock to generate the answer, saves the turn to AgentCore Memory, and returns the response to the browser.

## ⚙️ Key details
The solution implements five controls to enforce data residency. A critical aspect involves how Amazon Bedrock is invoked. While cross-Region inference profiles (identified by prefixes like `us.`, `eu.`, `apac.`, or `global.`) can route requests to other Regions, this solution uses direct model invocation with a base model ID to keep inference local.

| Component | Function |
| :--- | :--- |
| Strands Agents SDK | Builds the agent logic running in AWS Lambda |
| AgentCore Gateway | Exposes database query tools via MCP |
| AgentCore Memory | Stores conversation history for follow-up questions |
| AWS Amplify Hosting | Serves static page files through Amazon CloudFront |
| AWS WAF | Inspects each request via a web ACL |

The architecture also enforces residency through IAM permissions. The IAM role for the Agent Lambda function is restricted to allow `bedrock:InvokeModel` and `bedrock:InvokeModelWithResponseStream` only on the configured foundation model in the target Region. It explicitly excludes permissions for any inference profile Amazon Resource Names (ARNs), preventing the agent from invoking geographic cross-Region profiles.

## 💡 Why it matters
This approach addresses the specific need for workloads that require a single-Region data path for auditing and compliance. By using a base model ID and restricting IAM permissions to exclude inference profile ARNs, the solution ensures that model processing does not leave the designated Region. This is particularly relevant for environments in India, which has two AWS Regions (Mumbai and Hyderabad), where strict data residency may be required for certain data types. The provided repository allows developers to deploy this pattern using fully synthetic data to test the architecture before applying it to production workloads.

![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/17/Figure-1-architecture.png)

#AWS #AmazonBedrock #DataResidency #AIAgents #StrandsSDK

---

*Source: [Build a data-residency-compliant AI assistant with Amazon Bedrock AgentCore | Amazon Web Services](https://aws.amazon.com/blogs/security/build-a-data-residency-compliant-ai-assistant-with-amazon-bedrock-agentcore/)*
