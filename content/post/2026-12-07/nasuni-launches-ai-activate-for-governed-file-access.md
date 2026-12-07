---
title: "Nasuni Launches AI Activate for Governed File Access"
slug: "nasuni-launches-ai-activate-for-governed-file-access"
description: "Nasuni, an AWS Partner serving more than 1,300 enterprise customers, has launched AI Activate, a hosted add-on to its File Data Platform that makes stored files AI-ready without duplicating data or..."
date: 2026-12-07T22:12:04+05:30
tags: [Nasuni, AWS, MCP, AIData, AmazonBedrock]
categories: ["AI", "Machine Learning", "Cloud Infrastructure", "Data Management", "AWS"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/03/ML-22313-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# Nasuni Launches AI Activate for Governed File Access

Nasuni, an AWS Partner serving more than 1,300 enterprise customers, has launched AI Activate, a hosted add-on to its File Data Platform that makes stored files AI-ready without duplicating data or reworking governance.

## 🔍 Overview

AI Activate is designed to connect Model Context Protocol (MCP)-compatible AI applications to file data stored in Nasuni volumes. It allows customers to provide read-only access to AI apps while ensuring that existing file permissions apply to each request. This approach keeps files in their original object storage location, avoiding the need for separate copies of data for AI use.

The product addresses the cost and time associated with building a custom governed AI data-access layer. Nasuni estimates that building an equivalent solution from scratch could cost $400,000–$600,000 before ongoing maintenance, whereas AI Activate can be deployed in weeks compared to quarters of engineering work for a custom pipeline.

## 🧩 How it works

Nasuni selected the Model Context Protocol (MCP), an open standard for connecting AI applications to tools and data, to facilitate this integration. The architecture relies on Amazon Bedrock AgentCore, which provides managed hosting for MCP servers. Key technical components include:

*   **MCP Server:** Runs on AgentCore runtime, packaging the server as a container to act as managed infrastructure without requiring customers to deploy additional infrastructure.
*   **Permission Enforcement:** Nasuni enforces permissions pre-query, checking access against a permission-aware index before returning results to ensure that file-level permissions are respected for every request.
*   **Client Compatibility:** Supports remote, multi-tenant MCP servers that can be used by MCP-compatible clients, such as Claude Desktop and ChatGPT, with nothing to install on the customer’s side.

## ⚙️ Key details

The solution integrates deeply with AWS services to handle storage, security, and observability:

| AWS Service | Function in AI Activate |
| :--- | :--- |
| Amazon S3 | Underlying file storage |
| Amazon S3 Object Lambda | Data access |
| Amazon Bedrock AgentCore | Managed hosting for MCP servers |
| Amazon EKS | Hosting the search indexing pipeline and permission-aware index built on self-managed OpenSearch |
| Amazon DynamoDB | Encrypted tenant configuration records |
| AWS Key Management Service (KMS) | Encryption for tenant configuration records |
| Amazon API Gateway & Lambda | Authentication endpoints |
| Amazon CloudFront, Route 53 & ACM | Global edge delivery, DNS, and TLS certificates |
| AWS Systems Manager & CloudWatch | Configuration and observability |

Requests from MCP clients pass through the AWS edge to the MCP server on AgentCore runtime, where permissions are checked against the permission-aware index in the data tier.

## 🚀 Availability

Nasuni chose AgentCore soon after it launched and, with support from the AWS Prototyping and AI Customer Engineering (PACE) team, built the initial proof of concept in January 2026. The company validated the architecture with a prototype on AgentCore and finalized the production design in early April. AI Activate reached general availability (GA) on September 30, 2026, approximately eight months after kickoff.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/03/ML-22313-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/03/ML-22313-2.jpg)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/03/ML-22313-3.jpg)

#Nasuni #AWS #MCP #AIData #AmazonBedrock

---

*Source: [Governed AI access to file data with Nasuni and Amazon Bedrock AgentCore | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/governed-ai-access-to-file-data-with-nasuni-and-amazon-bedrock-agentcore/)*
