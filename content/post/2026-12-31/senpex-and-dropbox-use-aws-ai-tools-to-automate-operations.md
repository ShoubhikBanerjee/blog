---
title: "Senpex and Dropbox Use AWS AI Tools to Automate Operations"
slug: "senpex-and-dropbox-use-aws-ai-tools-to-automate-operations"
description: "Two companies, Senpex and Dropbox, have implemented new AI-driven solutions to streamline their internal operations. Senpex, a last-mile delivery platform, built a self-serve logistics agent on..."
date: 2026-12-31T18:08:56+05:30
tags: [AIAgents, AmazonBedrock, AWSQuick, Automation, MCP]
categories: ["AI", "AI Agents", "Generative AI", "Workflow Automation", "Enterprise AI"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/17/ML-22316-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Senpex and Dropbox Use AWS AI Tools to Automate Operations

Two companies, Senpex and Dropbox, have implemented new AI-driven solutions to streamline their internal operations. Senpex, a last-mile delivery platform, built a self-serve logistics agent on Amazon Bedrock AgentCore to give its dispatchers instant access to live operational data. Simultaneously, Dropbox, a file sharing and collaboration company, used AWS Quick to transform its product launch process by automating the aggregation of content from multiple systems.

## 🔍 Overview

Senpex manages hundreds of active drivers and thousands of daily orders across the United States and Canada. Its business relies on meeting delivery service-level agreements (SLAs), as delayed or missed deliveries result in penalties and customer churn. Previously, Senpex dispatchers were reactive rather than proactive; identifying orders at risk of breaching an SLA required waiting for a developer to write a database query, a process that took minutes to hours. This delay often meant issues surfaced too late to prevent missed deliveries. Additionally, driver performance tracking was manual, lacking transparent metrics for incentives or coaching.

Dropbox identified a similar bottleneck in its product launch readiness process. Each launch required gathering and synthesizing information from over 20 data sources, including JIRA, Confluence, Figma, and Slack. This manual process involved hours of collective effort from teams across product, engineering, QA, support, and marketing. The distributed nature of this information introduced potential for errors, such as overlooked features or formatting inconsistencies, and prevented teams closest to the content from automating workflows without dedicated engineering support.

## 🧩 How it works

To solve these problems, Senpex partnered with New Math Data, an AWS Premier Tier Services Partner, to build a Model Context Protocol (MCP) server on Amazon Bedrock AgentCore. This allows Senpex dispatch and operations teams to query operational data in plain language without SQL knowledge, receiving answers in under 60 seconds. The solution is built using FastMCP and utilizes Anthropic Claude on Amazon Bedrock.

Dropbox deployed the Launch Readiness Content Orchestration Platform (LRCOP) using AWS Quick Flows and AWS Quick Knowledge Bases. This platform automatically ingests content from multiple data source systems, uses agentic Retrieval-Augmented Generation (RAG) to retrieve and synthesize relevant information scoped to a specific product release, and generates structured documentation through specialized AI agents. The LRCOP architecture follows a four-stage pipeline (Retrieve, Analyze, Generate, Deliver) implemented entirely within AWS Quick, using Amazon Simple Storage Service (Amazon S3) as the content staging layer.

## ⚙️ Key details

The choice of platform provided specific technical advantages for both organizations. For Senpex, Amazon Bedrock AgentCore offered:
*   **Managed hosting:** The AgentCore runtime manages container hosting, scaling, health checks, and MCP protocol handling, replacing the need for custom infrastructure.
*   **Identity and observability:** AgentCore Identity integrates with Auth0, the OAuth provider used by the solution.
*   **Framework flexibility:** AgentCore works with any framework or model, allowing New Math Data to use FastMCP and Anthropic Claude.

For Dropbox, AWS Quick provided a native, integrated solution combining workflow orchestration, Knowledge Base ingestion, and generative AI capabilities in a single, fully managed service. This low-code, AI-powered approach allowed business teams to own the process end-to-end without provisioning infrastructure or writing embedding code. Previously, building a custom pipeline in-house would have required dedicated data engineering effort to stand up ingestion pipelines and convert raw content into vector embeddings.

## 💡 Why it matters

By centralizing data access and automating content compilation, both companies have moved from reactive manual processes to proactive, automated systems. Senpex can now make real-time operational decisions without scarce technical resources, while Dropbox can reduce preparation time, standardize launch processes, and free up capacity for higher-value strategic content review.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/17/ML-22316-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/17/ML-22316-2.jpg)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/17/ML-22316-3.jpg)

#AIAgents #AmazonBedrock #AWSQuick #Automation #MCP

---

*Source: [How Senpex built a logistics MCP server on Amazon Bedrock AgentCore | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/how-senpex-built-a-logistics-mcp-server-on-amazon-bedrock-agentcore/)*
*Source: [Dropbox transforms product launch process with AWS Quick | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/dropbox-transforms-product-launch-process-with-aws-quick/)*
