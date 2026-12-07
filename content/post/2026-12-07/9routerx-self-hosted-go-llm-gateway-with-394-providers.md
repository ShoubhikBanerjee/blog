---
title: "9RouterX: Self-Hosted Go LLM Gateway with 394 Providers"
slug: "9routerx-self-hosted-go-llm-gateway-with-394-providers"
description: "9RouterX is a newly released open-source, self-hosted LLM gateway written in Go that functions as a native alternative to LiteLLM and 9Router. It compiles into a single binary, eliminating Node.js..."
date: 2026-12-07T22:12:04+05:30
tags: [LLM, SelfHosted, Go, APIGateway, DevTools]
categories: ["AI", "AI Infrastructure", "Developer Tools", "Large Language Models", "Open Source"]
image: "https://avatars.githubusercontent.com/u/259196357?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# 9RouterX: Self-Hosted Go LLM Gateway with 394 Providers

9RouterX is a newly released open-source, self-hosted LLM gateway written in Go that functions as a native alternative to LiteLLM and 9Router. It compiles into a single binary, eliminating Node.js runtime overhead, and is designed to resolve operational bottlenecks in AI-assisted software engineering, such as fragmented subscriptions and bloated tool context windows.

## 🧩 How it works
The gateway operates locally on loopback port 20128 by default and includes an embedded Svelte 5, Vite, and Tailwind 4 dashboard. It exposes routes for Chat Completions, Anthropic Messages, Responses, embeddings, model catalogs, Ollama-compatible chat, MCP, and A2A. Key capabilities include:
*   **Smart 3-Tier Cascade:** Automatically routes requests from active Subscription tiers (via OAuth or web-cookie) to Cheap API providers (such as DeepSeek, Groq, Fireworks, or Nebius), and finally to Free-Tier or Keyless models when primary limits are exhausted.
*   **20–40% Token Saver Suite:** Reduces tool-output token consumption using built-in RTK compression and 50+ ready-made per-context strategies.
*   **Reversible Context Compaction:** Manages context windows to prevent bloat in CLI tool outputs.
*   **Per-Key Budgets:** Provides financial governance for API keys.

## ⚙️ Key details
The provider registry and model catalog are structured as follows:

| Category | Count/Detail |
| :--- | :--- |
| Total Built-in Providers | 394 |
| API-key Entries | 317 |
| OAuth-category Entries | 35 |
| Free-category Entries | 31 |
| Web-cookie Entries | 11 |
| Cataloged Free Models | 245 (across 37 providers) |
| Keyless Free Models | 24 |

*   The system supports 5 build targets resulting in 1 binary.
*   It integrates with Claude Code, Cursor, Codex, and Cline.
*   Authentication modes vary by provider; for example, Antigravity still requires Google OAuth even within the free catalog.
*   All catalog categories are not guaranteed to represent distinct authentication-flow counts.

## 💡 Why it matters
Autonomous coding agents often consume large amounts of input tokens reading raw terminal logs, directory trees, and build outputs. 9RouterX addresses these issues at the gateway layer before requests leave the local machine, preventing interruptions from 429 rate-limit errors and controlling token billing across fragmented subscription and free-tier services.

#LLM #Self-Hosted #Go #APIGateway #DevTools

---

*Source: [yanstd888/9routerx](https://github.com/yanstd888/9routerx)*
