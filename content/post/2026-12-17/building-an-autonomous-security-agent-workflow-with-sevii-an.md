---
title: "Building an Autonomous Security Agent Workflow with Sevii and Amazon Bedrock"
slug: "building-an-autonomous-security-agent-workflow-with-sevii-and-amazon-bedrock"
description: "Sevii built an Autonomous Defense and Remediation (ADR) platform on Amazon Web Services (AWS). The platform uses Amazon Bedrock to execute autonomous agents known as Cyber Warriors, which identify..."
date: 2026-12-17T18:15:59+05:30
tags: [Sevii, AWS, AmazonBedrock, CyberSecurity, AIagents]
categories: ["AI", "Cloud Infrastructure", "Security", "AI Agents", "Generative AI"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/15/ML-22300-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Building an Autonomous Security Agent Workflow with Sevii and Amazon Bedrock

Sevii built an Autonomous Defense and Remediation (ADR) platform on Amazon Web Services (AWS). The platform uses Amazon Bedrock to execute autonomous agents known as Cyber Warriors, which identify threats, investigate hypotheses, and remediate confirmed vulnerabilities. 

## 🧩 How it works

The ADR platform operates at Level 6 on Sevii’s autonomy scale. At this level, the system uses external and internally generated cyber intelligence to identify threats relevant to a customer. The architecture relies on several AWS services to manage the data and agent execution:

*   **Amazon Managed Streaming for Apache Kafka (Amazon MSK)** processes tens of thousands of security and intelligence messages per day.
*   **AWS Lambda** normalizes the events for investigation.
*   **Amazon EC2** hosts the platform workflows that connect AWS services with third-party endpoint detection and response (EDR), identity, and SIEM tools such as CrowdStrike Falcon.
*   **Amazon Bedrock AgentCore Web Search Tool** retrieves current documentation on vulnerabilities, software upgrades, and remediation procedures to inform remediation paths.

## ⚙️ Key details

Security and governance are central to the platform's design. Sevii protects the workflow with least-privilege AWS Identity and Access Management (IAM) policies that restrict which workloads and administrators can invoke approved models, access supporting data, and change configuration. 

*   Workloads use temporary credentials.
*   Administrative access is protected by multi-factor authentication (MFA).
*   AWS PrivateLink interface VPC endpoints, security groups, and endpoint policies restrict connectivity between application workloads and Amazon Bedrock.
*   Model providers do not have access to customer prompts and completions.

Customers govern the actions of the Cyber Warriors through Sevii Guards, which are the platform’s own policy controls. This allows customers to define which actions agents can perform autonomously and which require human approval. Sevii also removes variability in model inference costs, offering customers a fixed price per protected asset.

## 💡 Why it matters

The speed of modern cyber threats necessitates automated responses. CrowdStrike’s 2026 Global Threat Report found that the average eCrime breakout time fell to 29 minutes in 2025, with the fastest observed breakout taking 27 seconds. Additionally, VulnCheck found that 23.43 percent of Known Exploited Vulnerabilities showed evidence of exploitation on or before public disclosure in the first half of 2026.

The ADR platform is designed to handle large-scale environments. For example, one Fortune 100 life-sciences organization has roughly 2.1 million assets, and a school district among the 10 largest in the US has approximately 100,000 assets serving about 300,000 students and faculty members. ADR connects to existing tools through secure APIs, and its Enterprise module supports laptops, desktops, and servers. 

An example of the workflow in action involved an EDR detection that identified a remote access trojan (RAT) communicating with a command-and-control (C2) server at a known malicious IP address. A Cyber Warrior investigated the detection using EDR graphs, SIEM data, indicators of compromise, and information from prior cases involving the asset. The Warrior determined that the detection was a true positive and developed a plan to isolate the C2 connection and remove the persistent RAT from the endpoint.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/15/ML-22300-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/15/ML-22300-2.png)

#Sevii #AWS #AmazonBedrock #CyberSecurity #AIagents

---

*Source: [Build agentic customer research workflows with AWS Quick and Listen Labs | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/build-agentic-customer-research-workflows-with-aws-quick-and-listen-labs/)*
*Source: [How Sevii builds autonomous cyber defense agents with Amazon Bedrock | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/how-sevii-builds-autonomous-cyber-defense-agents-with-amazon-bedrock/)*
