---
title: "AIdea Server V3 enters development as Personal AI Agent runtime"
slug: "aidea-server-v3-enters-development-as-personal-ai-agent-runtime"
description: "AIdea Server is evolving into the backend runtime for an open-source Personal AI Agent. The project's next major iteration, V3, is currently in development on the `main` branch and has no official..."
date: 2026-12-06T22:07:20+05:30
tags: [AIagents, OpenSource, LLM, StableDiffusion]
categories: ["AI", "AI Agents", "Large Language Models", "Open Source", "Backend Development"]
image: "https://avatars.githubusercontent.com/u/2330911?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# AIdea Server V3 enters development as Personal AI Agent runtime

AIdea Server is evolving into the backend runtime for an open-source Personal AI Agent. The project's next major iteration, V3, is currently in development on the `main` branch and has no official release yet. Users seeking stability for daily use or self-hosting are directed to V2.

## 🧩 How it works

AIdea is a comprehensive application supporting GPT and domestic large language models like Tongyi Qianwen and Wenxin Yiyan. It integrates Stable Diffusion capabilities for text-to-image, image-to-image, SDXL1.0, super-resolution, and image coloring.

The V3 architecture aims to support a broader range of models, including Claude, GPT, Gemini, Grok, DeepSeek, Qwen, Kimi, GLM, Doubao, and MiniMax. Access to these models is facilitated through OpenRouter and custom OpenAI-compatible endpoints.

## ⚙️ Key details

The existing Go service follows the V2 architecture found in the `v2.x` source tree. It utilizes Glacier for dependency injection and Eloquent for database access.

The V3 architecture is still evolving, but its structure includes:

*   `main.go`: Service entry point
*   `api/`: OpenAI-compatible and billing APIs
*   `server/`: AIdea client API
*   `pkg/`: Model adapters and data access
*   `internal/`: Payments, task queues, and billing logic
*   `config/`, `migrate/`: Configuration and database migrations

| Version | Status / Reference | Purpose |
| :--- | :--- | :--- |
| V3 | `main` branch | Personal AI Agent runtime, in development and unreleased |
| V2 | `v2.x` branch / `2.0.1` tag | For daily use or self-hosting |
| V1 | Date-based release tags | Archived historical releases |

## 🚀 Availability

V3 is in development on `main` and has no official release yet. V2 is available for daily use or self-hosting via the `v2.x` branch or the frozen snapshot tag `2.0.1`.

#AIagents #OpenSource #LLM #StableDiffusion

---

*Source: [mylxsw/aidea-server](https://github.com/mylxsw/aidea-server)*
