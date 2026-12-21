---
title: "Introduction of AI-IAM for Multi-Tenant AI Agent Identity and Security"
slug: "introduction-of-ai-iam-for-multi-tenant-ai-agent-identity-and-security"
description: "AI-IAM has been introduced as a self-hosted, multi-tenant identity and access management (IAM) platform specifically designed for AI agents. Built using Java 17, Spring Boot 3.5, PostgreSQL, and Vue..."
date: 2026-12-21T22:07:33+05:30
tags: [AIAgents, IAM, Cybersecurity, OAuth, MCP]
categories: ["AI", "AI Agents", "Cybersecurity", "Software Engineering"]
image: "https://avatars.githubusercontent.com/u/362449463?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Introduction of AI-IAM for Multi-Tenant AI Agent Identity and Security

AI-IAM has been introduced as a self-hosted, multi-tenant identity and access management (IAM) platform specifically designed for AI agents. Built using Java 17, Spring Boot 3.5, PostgreSQL, and Vue 3, it provides OAuth 2.0 (authorization code + PKCE) support to manage permissions for LLMs, workflow orchestrators, and Model Context Protocol (MCP) tool servers.

## 🔍 Overview
Traditional IAM systems are designed for human login sessions and are often insufficient for AI agents, which can leak broad user sessions or rely on static shared API keys. AI-IAM enforces audience isolation and least-privilege principles by treating AI agents as first-class entities with specific scope caps.

## 🧩 How it works
- **Agent Authentication**: Uses `sk_live_...` keys (AI or MCP only) that are SHA-256 hashed at rest.
- **MCP Gateway**: Implements MCP Streamable HTTP and HTTP+SSE, filtering `tools/list` by caller scopes and recording all `tools/call` invocations.
- **Zero-Trust Enforcement**: Rejects `aud=portal` at gateways, requiring explicit exchange and manual JWT verification via APISIX forward-auth.
- **Org Integration**: Supports organization synchronization with DingTalk and Fxiaoke, allowing for hierarchical permission groups and application-scoped roles.

## ⚙️ Key Details
- **Security**: Requires RS256 for JWT keys; prod startup validation fails closed on weak or missing keys.
- **Accountability**: Binds optional `userId` for acting-on-behalf-of attribution.
- **Management**: Centralizes permission bundles, user access roles, and API key issuance in a single interface.

#AIAgents #IAM #Cybersecurity #OAuth #MCP

---

*Source: [kestrelsnapshot/anthropic-mastra-kit](https://github.com/kestrelsnapshot/anthropic-mastra-kit)*
*Source: [coil692/llamaindex-vitest-testing-kit](https://github.com/coil692/llamaindex-vitest-testing-kit)*
*Source: [falconer1340/vector-search-rag-kit](https://github.com/falconer1340/vector-search-rag-kit)*
*Source: [huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM)*
