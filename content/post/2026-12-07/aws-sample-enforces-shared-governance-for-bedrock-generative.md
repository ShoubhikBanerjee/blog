---
title: "AWS sample enforces shared governance for Bedrock generative AI inference"
slug: "aws-sample-enforces-shared-governance-for-bedrock-generative-ai-inference"
description: "AWS has released a Governed generative AI inference solution on Amazon Bedrock sample that demonstrates how to deploy a shared set of controls for supported clients that invoke models in Amazon..."
date: 2026-12-07T22:12:04+05:30
tags: [AmazonBedrock, AWS, AIagents, Security, GenerativeAI]
categories: ["AI", "AI Agents", "Security & Identity", "Cloud Computing", "Machine Learning"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/24/ML-22004-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# AWS sample enforces shared governance for Bedrock generative AI inference

AWS has released a Governed generative AI inference solution on Amazon Bedrock sample that demonstrates how to deploy a shared set of controls for supported clients that invoke models in Amazon Bedrock. This development provides a framework for managing access to both developer-focused coding agents and business-oriented desktop assistants through a unified identity and access management structure.

## 🔍 Overview
The solution addresses two distinct user needs:
- Developers who want to use coding agents such as Claude Code, OpenCode, Codex CLI, Pi, and Aider.
- Business teams who want a desktop assistant such as Claude Desktop or ChatGPT Work, where internal applications call models through the AWS SDKs.

The sample generates configurations for the supported coding agents and allows business users to run Claude Desktop with managed configuration on each user’s machine. Internal applications can call Amazon Bedrock through the AWS SDKs using the signed-in user’s temporary credentials.

## 🧩 How it works
With the default Direct STS federation, the solution uses two required components and several optional modules:
- An AWS CloudFormation template creates an IAM OIDC identity provider that trusts the user's Identity Provider (IdP), plus a federated IAM role.
- A Go binary named credential-process runs on each user’s machine as an external credential process.

The workflow operates as follows:
- Users sign in with their OpenID Connect (OIDC) IdP.
- AWS Security Token Service (AWS STS) issues temporary credentials that IAM scopes to approved models and Regions.
- The coding agent or Claude Desktop asks credential-process for credentials, reusing a cached one or getting a new one through a token refresh or browser sign-in with Proof Key for Code Exchange (PKCE).
- The credential-process helper exchanges the ID token with AWS STS, which checks it against the IAM OIDC identity provider and the role trust policy, then returns temporary credentials.
- The client invokes Anthropic Claude models in Amazon Bedrock directly with those credentials.
- Claude Desktop uses a short-term Amazon Bedrock API key that credential-process generates from these credentials.

Clients that support `credential_process` in an AWS profile, such as the AWS CLI, need no sign-in code. Clients that get AWS credentials from the AWS profile that the sample installs use the same sign-in, IAM policy, and optional quota check.

## ⚙️ Key details
The solution applies specific governance controls via IAM policies and optional modules:
- The role’s policy denies the bedrock-mantle endpoint.
- By default, the policy allows only Anthropic models.
- Regional calls are limited to allowed Regions.
- The role’s maximum session duration matches the Max session duration set in `gip init`, which is 12 hours by default.

Separate stacks add four optional modules:
- Server-side metering and guardrails are service-side and apply per account and Region.
- Per-user quotas and client telemetry are client-side.

Administrators can allow OpenAI models, including the open-weight gpt-oss models, when deploying the solution. Developers can choose a model supported by their coding agent, unless the walkthrough restricts Claude Code’s model selection. AWS CloudTrail records each Amazon Bedrock call under the role session name, including calls made by Claude Desktop using its short-term API key.

## 💡 Why it matters
This sample ensures that governance controls are consistent across various clients. It explicitly notes that sign-in requires a person at a browser, meaning the sample’s sign-in and federated role do not cover unattended workloads such as continuous integration jobs. The approach ensures that whether a user is a developer using a CLI agent or a business user using a desktop application, they operate under the same scoped temporary credentials and auditing standards.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/24/ML-22004-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/24/ML-22004-2.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/24/ML-22004-3.png)

#AmazonBedrock #AWS #AIagents #Security #GenerativeAI

---

*Source: [Build a governed generative AI inference solution on Amazon Bedrock | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/build-a-governed-generative-ai-inference-solution-on-amazon-bedrock/)*
