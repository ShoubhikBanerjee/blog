---
title: "Go utilities for Google ADK support OpenAI and Anthropic clients"
slug: "go-utilities-for-google-adk-support-openai-and-anthropic-clients"
description: "A new set of Go utilities for Google's Agent Development Kit (ADK) has been released, providing production-ready implementations for core agent infrastructure. The package includes LLM clients,..."
date: 2026-12-18T22:09:11+05:30
tags: [Go, GoogleADK, LLM, Anthropic, OpenAI]
categories: ["AI", "AI Agents", "Machine Learning", "Developer Tools"]
image: "https://avatars.githubusercontent.com/u/61636487?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Go utilities for Google ADK support OpenAI and Anthropic clients

A new set of Go utilities for Google's Agent Development Kit (ADK) has been released, providing production-ready implementations for core agent infrastructure. The package includes LLM clients, session management, and observability features.

## 🧩 How it works
The repository provides implementations for several key components:
*   **LLM Clients:** Supports OpenAI Chat Completions, OpenAI Responses, and Anthropic Claude.
*   **Session Management:** Uses Redis for session persistence.
*   **Long-term Memory:** Leverages PostgreSQL and pgvector for semantic search.
*   **Artifact Storage:** Provides filesystem-based persistence with versioning.
*   **Context Guard:** Manages context windows automatically using LLM-powered summarization.
*   **Langfuse:** An observability plugin that traces LLM calls with full payload and token usage data.

## ⚙️ Key details
The LLM clients are compatible with the OpenAI API and OpenAI-compatible providers such as Ollama, OpenRouter, and Azure OpenAI.
*   **OpenAI Handling:** By default, the client is OpenAI-pure, reading and sending no provider-specific fields. Reasoning is returned as a separate field on the assistant message. Providers that diverge from the documented OpenAI wire shape can plug in a dialect. For OpenRouter, request-side reasoning controls are sent via `ExtraBody`.
*   **Anthropic Claude:** Supports two distinct reasoning APIs that must be selected per model via `ThinkingMode`:
    *   **Classic (`"enabled"`):** Budget-based. `ThinkingBudgetTokens` must be at least 1024 and strictly less than `MaxOutputTokens`. Accepted by Claude 3.7, Sonnet 4, and Opus 4.
    *   **Adaptive (`"adaptive"`):** Effort-based. Uses `ThinkingEffort` set to values like "low".

#Go #GoogleADK #LLM #Anthropic #OpenAI

---

*Source: [achetronic/adk-utils-go](https://github.com/achetronic/adk-utils-go)*
