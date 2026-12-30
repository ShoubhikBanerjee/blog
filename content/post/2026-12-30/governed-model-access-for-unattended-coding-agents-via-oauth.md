---
title: "Governed Model Access for Unattended Coding Agents via OAuth and AgentCore Gateway"
slug: "governed-model-access-for-unattended-coding-agents-via-oauth-and-agentcore-gateway"
description: "Coding agents have moved beyond the developer's laptop into unattended remote environments: autonomous agentic software factories, continuous integration (CI) pipelines, and workflows triggered by a..."
date: 2026-12-30T12:10:15+05:30
tags: [AmazonBedrock, AgentCore, ClaudeCode, OAuth, CodingAgents, LLMGateway]
categories: ["AI", "AI Agents", "Machine Learning", "Identity and Access Management", "Developer Tools"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/23/ML-21862-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Governed Model Access for Unattended Coding Agents via OAuth and AgentCore Gateway

Coding agents have moved beyond the developer's laptop into unattended remote environments: autonomous agentic software factories, continuous integration (CI) pipelines, and workflows triggered by a ticket or a failing test. A prior post showed how to host these agents on Amazon Bedrock AgentCore. This post covers the other half: how unattended agents get governed access to the models that power them, using Amazon Bedrock AgentCore gateway inference targets and the OAuth 2.0 client credentials grant.

## 🔍 Overview

Large enterprises typically route model traffic through a central LLM gateway that authenticates every caller against the enterprise identity provider (IdP). When an agent runs unattended—say, in a CI pipeline that applies the fix from a newly published security advisory, or in a workflow that processes incoming data records—it needs its own machine identity, separate from the identity of any human who might invoke it.

The pattern described here is not tied to AgentCore gateway specifically. If you already run a central LLM gateway, your agents can use the same client credentials flow with it, as long as it validates tokens from your IdP and serves an API that Claude Code supports.

## 🧩 How it works

The sample, **Claude Code with Gateway inference targets**, runs Claude Code headless on AgentCore runtime and sends its model requests through AgentCore gateway.

- On each invocation, the agent asks AgentCore identity for a short-lived JWT.
- AgentCore identity holds the OAuth client credentials and runs the client credentials grant against your IdP, so you do not need to pass the client secret to the agent code. No user or browser is involved.
- Claude Code sends each request to the gateway with the JWT in the `Authorization: Bearer` header.
- The gateway validates the token's signature, client, and scope with a custom JWT authorizer pointed at your IdP.
- An inference target that uses the bedrock-mantle connector then forwards the request to Amazon Bedrock, signed with the gateway's IAM role.
- The gateway serves the Anthropic Messages API, so Claude Code can use it as an Anthropic-compatible endpoint.

You register each agent (or class of agents) as an OAuth client in your IdP. The agent exchanges its client ID and secret for a short-lived JSON Web Token (JWT).

## ⚙️ Key details

This design gives four properties that matter for unattended agents:

- **No human in the loop.** The token exchange is a single HTTPS call, so an agent can authenticate the moment its session starts.
- **One identity plane.** The agent's identity lives in the same IdP as the rest of your workloads (for example Okta, Ping Identity, or Amazon Cognito), so audit, scopes, and revocation stay in one system.
- **No AWS credential for model access in the agent.** Amazon Bedrock access is granted only to the gateway's IAM role. The agent authenticates to the gateway with a short-lived token and has no Amazon Bedrock permissions of its own.
- **Small, revocable scope.** If an agent environment experiences inadvertent access, the exposure is one OAuth client. You disable it at the IdP without touching IAM, and tokens already issued expire within their short lifetime.

Through the gateway, you can use the model capabilities that agentic coding commonly depends on:

- Prompt caching
- Extended thinking
- Image input
- Tool use

The sample includes a script you can run to check each of these for the models you choose.

## 🛠️ Provisioning and prerequisites

Step 1 of the sample script creates the following resources and records each ID in `.provision-state.json` so you can resume or clean up if a run stops midway:

| Resource | Purpose |
|---|---|
| Cognito user pool with a resource server defining the `bedrock-gateway/invoke` scope | IdP identity plane for the agent |
| App client restricted to the `client_credentials` grant | The agent's OAuth identity |
| IAM role for the gateway, trusted by `bedrock-agentcore.amazonaws.com` | Signatory for Amazon Bedrock calls |
| Gateway with a custom JWT authorizer | Validates the agent's token |
| Inference target named *mantle*, using the bedrock-mantle connector | Forwards requests to Amazon Bedrock |

To deploy the sample you need:

- An AWS account with access to Amazon Bedrock AgentCore and the Claude models you plan to use in your Region
- The AWS Command Line Interface (AWS CLI) configured with credentials
- Python 3.10 or later, and a recent version of `boto3` that supports inference gateway targets (`pip install --upgrade boto3`)
- Docker with buildx and support for building `linux/arm64` images (included in Docker Desktop and ARM64 hosts; on x86_64 Linux, install QEMU emulation first)

The sample uses Amazon Cognito as the IdP so it runs in a single account. To use your enterprise IdP instead, point the authorizer at its OpenID Connect discovery URL.

## 💡 Why it matters

AgentCore gateway acts as a managed LLM gateway with no software for you to operate. By keeping model access behind the gateway's IAM role and giving each agent a small, revocable OAuth scope, enterprises can run unattended coding agents in CI pipelines or data-processing workflows without distributing AWS credentials to agent code. The same pattern extends to any central LLM gateway that validates IdP tokens and exposes an API Claude Code supports.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/24/ML-21862-figure1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/23/ML-21862-2.jpg)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/23/ML-21862-3.jpg)

#AmazonBedrock #AgentCore #ClaudeCode #OAuth #CodingAgents #LLMGateway

---

*Source: [No human, no browser, no problem: governed model access with Amazon Bedrock AgentCore | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/)*
