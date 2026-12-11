---
title: "AWS releases Security Architect Agent for open source MCP"
slug: "aws-releases-security-architect-agent-for-open-source-mcp"
description: "Today, AWS released Security Architect Agent for AWS (SA3), an open source Model Context Protocol (MCP) server that connects AI coding assistants with AWS Security Reference Architecture (AWS SRA)..."
date: 2026-12-11T12:10:48+05:30
tags: [AWS, MCP, SecurityArchitecture, AIAgents, OpenSource]
categories: ["AI", "AI Agents", "Security", "Cloud Computing", "Developer Tools"]
image: "https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/09/Request-flow-draft-social.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# AWS releases Security Architect Agent for open source MCP

Today, AWS released Security Architect Agent for AWS (SA3), an open source Model Context Protocol (MCP) server that connects AI coding assistants with AWS Security Reference Architecture (AWS SRA) best practices and tooling.

## 🧩 Overview

SA3 is designed to embed security best practices into builder workflows through natural language interaction, helping to speed up security architecture builds. The tool compares an organization’s structure with AWS SRA and produces a design and implementation plan scoped to that organization in a single session, without leaving the integrated development environment (IDE). This process aims to reduce implementation timelines from months to hours and improve trust in AWS security posture with every build.

## ⚙️ How it works

SA3 builds on the assessment capabilities of SRA Verify, providing agent workflows, instructions, tooling, and approval gates to AI agents to produce a structured AWS SRA implementation plan aligned with the organization’s current state. 

- **Organizational Scoping**: SA3 develops plans based on the accounts an organization actually has, including opportunities to align the current organizational unit (OU) structure with the AWS SRA account layout.
- **Foundational Services**: The agent uses SA3 MCP server tools to read the organization structure in AWS Organizations and the configuration of Amazon GuardDuty, AWS Security Hub CSPM, AWS Config, and AWS CloudTrail.
- **Continuous Assessment**: SA3 checks the organization against AWS SRA-based security controls each time it runs and records findings locally so later runs can report what changed.

## ⏱️ Performance and Availability

In internal load testing with an organization of approximately 300 accounts, the assessment completed in about one minute and provided an actionable, prioritized remediation plan in under two minutes.

- **Deployment Requirements**: To deploy SA3, users need `uv`, `git`, and an MCP client such as Kiro or Claude Code.
- **Regional Limitations**: The knowledge base cannot currently be deployed in the `ap-southeast-1` or `us-west-1` AWS Regions because the Amazon Bedrock features it uses are not available there.
- **Two-Stage Deployment**: 
  - Steps 1 and 2 deploy the two role stacks to assess the organization; these stacks do not create resources that incur ongoing charges.
  - Steps 3 and 4 add the knowledge base when an implementation plan is desired.
- **Prerequisites**: The Security Tooling account must be a delegated administrator for at least one service, such as Amazon GuardDuty or AWS Security Hub, to read the organization. Additionally, users must turn on trusted access for AWS CloudFormation StackSets in the management account.

## 💡 Why it matters

AWS SRA provides prescriptive guidance for deploying AWS security services across a multi-account environment, specifying which services to use, which account each belongs in, and how they work together. By automating the alignment between an organization's current state and these prescriptive controls, SA3 allows teams to generate structured remediation plans quickly, integrating security governance directly into development workflows.

#AWS #MCP #SecurityArchitecture #AIAgents #OpenSource

---

*Source: [Introducing Security Architect Agent for AWS: An MCP server for AWS SRA alignment | Amazon Web Services](https://aws.amazon.com/blogs/security/introducing-security-architect-agent-for-aws-an-mcp-server-for-aws-sra-alignment/)*
