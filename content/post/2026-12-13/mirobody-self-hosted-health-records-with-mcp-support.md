---
title: "MiroBody: Self-Hosted Health Records with MCP Support"
slug: "mirobody-self-hosted-health-records-with-mcp-support"
description: "MiroBody is a new open-source, self-hosted health record that aggregates lab reports, wearables, and genetic data. It is designed to create a complete picture of a user's health by tracing every..."
date: 2026-12-13T22:07:43+05:30
tags: [MiroBody, MCP, SelfHostedAI, HealthTech, OpenSource]
categories: ["AI"]
image: "https://avatars.githubusercontent.com/u/232740533?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# MiroBody: Self-Hosted Health Records with MCP Support

MiroBody is a new open-source, self-hosted health record that aggregates lab reports, wearables, and genetic data. It is designed to create a complete picture of a user's health by tracing every number to its source and integrating with AI agents via Model Context Protocol (MCP). The system allows users to run the application with Docker and a single LLM key or keep models local using llama.cpp.

## 🧩 How it works
The core of MiroBody is a resolver that standardizes names and units across the application. This engine can process inputs in multiple languages and convert them into a unified vocabulary.

- **Instant Resolution**: Users with `uv` installed can run a command in their terminal to resolve specific medical terms without cloning a repository, installing Docker, or providing an API key.
- **Offline Capability**: While the first run requires a network connection to download Python and the package, the resolver works offline using a bundled vocabulary.
- **Standardization Examples**:

| Input Term | Resolution Result | Note |
| :--- | :--- | :--- |
| 血红蛋白 | 718-7 | Standardized |
| ヘモグロビン | 718-7 | Standardized |
| 血脂 | Unresolved | Names a category, not one test |

## ⚙️ Key details
MiroBody provides several deployment and integration options for users and AI developers.

- **MCP Integration**: The application includes a built-in MCP server. In Claude Code, agents can connect using the command `claude mcp add mirobody -- uvx --python 3.12 mirobody mcp`.
- **Agent Capabilities**: Once connected, AI agents can standardize names, readings, units, or complaints on the user's machine without requiring an API key.
- **Parsing Requirements**: Reading a whole report requires the `mirobody[parse]` module and a model key.
- **Local Execution**: The open-source edition keeps records on the user's own machine, allowing lab reports, wearables, and genetic files to flow into the system.

## 🚀 Availability
For users who prefer not to manage local dependencies, MiroBody is available via GitHub Codespaces.

- **Environment Setup**: GitHub prepares the environment automatically; users do not need to install Docker or Python locally.
- **Application Services**: The setup starts the app, Postgres, a worker, and synthetic demo data.
- **Authentication**: Users sign in as `you@mirobody.ai` with code `111111`.
- **Data Privacy**: The forwarded app port is private by default. The model service receives the documents and questions it processes, but the app and records run in GitHub's cloud.
- **Demo Data**: The demo holds 2,022 readings across the user's record and `mom@mirobody.ai`'s record (shared view-only).
- **Supported Providers**: Users can enter an API key for OpenRouter, OpenAI, Gemini, Anthropic, DeepSeek, DashScope, or any OpenAI-compatible gateway. The key is saved only after a real request succeeds.

#MiroBody #MCP #SelfHostedAI #HealthTech #OpenSource

---

*Source: [thetahealth/mirobody](https://github.com/thetahealth/mirobody)*
