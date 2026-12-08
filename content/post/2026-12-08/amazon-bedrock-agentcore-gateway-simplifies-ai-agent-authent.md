---
title: "Amazon Bedrock AgentCore Gateway simplifies AI agent authentication with three OAuth models"
slug: "amazon-bedrock-agentcore-gateway-simplifies-ai-agent-authentication-with-three-oauth-models"
description: "Amazon Bedrock AgentCore Gateway now handles authentication for AI coding agents, storing credentials and refreshing tokens automatically so that agents do not directly touch sensitive data. This..."
date: 2026-12-08T12:11:16+05:30
tags: [AmazonBedrock, AIagents, Authentication, MCP, AWS]
categories: ["AI", "AI Agents", "Cloud Computing", "Security", "Developer Tools"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/20/ML-21080-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon Bedrock AgentCore Gateway simplifies AI agent authentication with three OAuth models

Amazon Bedrock AgentCore Gateway now handles authentication for AI coding agents, storing credentials and refreshing tokens automatically so that agents do not directly touch sensitive data. This integration allows agents to open pull requests on GitHub, trigger builds on custom CI/CD systems, and call internal services through a single Model Context Protocol (MCP) endpoint.

## 🧩 How it works
The gateway signs outbound requests on the agent’s behalf for each registered backend. Instead of managing a different auth flow for every service, developers work against one MCP endpoint, which is the open standard agents use to discover and call tools. The system supports three primary authentication models:
*   **User OAuth (3LO):** The agent performs actions on behalf of the user, carrying their identity. The authorization code flow has the user grant consent in a browser, so the agent pauses until approval.
*   **Machine-to-machine OAuth (2LO):** The gateway calls the backend as a machine client. The user’s identity is not part of the request, so actions run under the client rather than a person. The gateway requests a token from an Amazon Cognito machine-to-machine user pool.
*   **IAM Role-based Signing:** The agent reaches internal MCP servers through the gateway’s service role.

## ⚙️ Key details
The accompanying GitHub repository includes configuration for the GitHub App, Amazon Cognito, and IAM. The gateway uses a JSON Web Token (JWT) authorizer tied to an Amazon Cognito user pool. On the agent side, a sign-in to the Cognito user pool returns an access token, which is saved in the agent’s MCP configuration (mcp.json) and sent as a Bearer token on each MCP call. The gateway checks the token first and rejects the call if it is missing or invalid. A fourth option, on-behalf-of token exchange, is also covered in the related documentation.

## 🚀 Availability
To set up the gateway, an AWS account with access to Amazon Bedrock AgentCore is required. The gateway must be created with MCP protocol version 2025-11-25, which adds URL-mode elicitation to surface the 3LO authorization URL to the client. Without this version, the consent flow does not complete. Changing the version after targets are registered requires recreating the gateway and re-registering existing targets.

## 💡 Why it matters
This solution provides a unified approach for securing AI agent interactions. By centralizing credential management and token refresh in the gateway, developers can build agents that interact with complex enterprise environments—such as GitHub and internal CI/CD pipelines—without exposing underlying credentials to the model.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/20/ML-21080-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/20/ML-21080-2.png)

#AmazonBedrock #AIagents #Authentication #MCP #AWS

---

*Source: [Unify multi-service authentication for AI agents with AgentCore Gateway | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/unify-multi-service-authentication-for-ai-agents-with-agentcore-gateway/)*
