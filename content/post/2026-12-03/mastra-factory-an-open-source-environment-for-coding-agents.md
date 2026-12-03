---
title: "Mastra Factory: An Open Source Environment for Coding Agents"
slug: "mastra-factory-an-open-source-environment-for-coding-agents"
description: "Mastra Factory is a new open source environment designed for building software with coding agents. It connects to a repository to turn issues into plans, implementations, and reviewed pull requests...."
date: 2026-12-03T22:10:54+05:30
tags: [Mastra, OpenSource, AIagents, CodingAgents, SoftwareDevelopment]
categories: ["AI", "AI Agents", "Software Development", "Open Source", "Developer Tools"]
image: "https://avatars.githubusercontent.com/u/149120496?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Mastra Factory: An Open Source Environment for Coding Agents

## 🔍 Overview
Mastra Factory is a new open source environment designed for building software with coding agents. It connects to a repository to turn issues into plans, implementations, and reviewed pull requests. The project includes the Factory Server and its configuration, which should be kept separate from the repository the agents are intended to change.

## 🧩 How it works
Scaffolding the project is done via `npm create factory`. This command provisions a platform project and a PostgreSQL database, writing credentials to the `.env` file. The template uses Mastra platform services for authentication and sandboxes, and PostgreSQL for storage. A single server serves both the Factory UI and API. After logging in through the Mastra platform, an onboarding wizard guides users to select the repository the agents should change. Teammates can independently choose their own issue sources. To work on a specific item, users find the issue in **Work → Intake**, select **Investigate**, and open its session to follow the agent's work.

## ⚙️ Key details
Configuration is managed through the Factory UI for model providers and issue sources, while server settings live in `.env` and require a restart to apply. The CLI generates `FACTORY_CREDENTIAL_ENCRYPTION_KEY` to encrypt stored model keys and integration secrets; this key must be preserved across restarts and deployments with a protected backup. Slack integration is bundled but disabled unless Slack credentials are set. A bot token alone cannot receive events or link Slack users, and an incomplete configuration causes the server to fail at startup rather than silently disabling the feature. For local development, `MASTRACODE_CHANNELS_PUBLIC_URL` should be set to an HTTPS tunnel origin, while deployments use `MASTRACODE_PUBLIC_URL` for the HTTPS Factory origin. 

When `MASTRA_PLATFORM_SECRET_KEY` or `MASTRA_PLATFORM_ACCESS_TOKEN` is set, `npm run dev` runs agent commands in local sandboxes, whereas deployments use Mastra platform sandboxes, which also require `MASTRA_PROJECT_ID` and `MASTRA_ENVIRONMENT_ID`. The server requires a `DATABASE_URL` pointing to a PostgreSQL database with pgvector; deployments to the Mastra platform receive this from the project's attached database. To run without the platform, developers can use `npm create factory -- --no-platform` to scaffold the self-hosted template. Additionally, a specific sandbox can be selected by passing `sandbox` to `MastraFactory` in `src/mastra/index.ts`.

## 🚀 Availability
Mastra Factory is available as an open source environment. The CLI reports the deployed Factory URL upon deployment.

#Mastra #OpenSource #AIagents #CodingAgents #SoftwareDevelopment

---

*Source: [mastra-ai/template-factory](https://github.com/mastra-ai/template-factory)*
