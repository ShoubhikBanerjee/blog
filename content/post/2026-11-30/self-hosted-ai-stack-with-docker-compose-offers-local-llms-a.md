---
title: "Self‑Hosted AI Stack with Docker Compose Offers Local LLMs and AI Services"
slug: "selfhosted-ai-stack-with-docker-compose-offers-local-llms-and-ai-services"
description: "A new self‑hosted AI stack that runs via Docker Compose was released, enabling users to run local large language models and a suite of AI services on a Linux server."
date: 2026-11-30T18:09:48+05:30
tags: [SelfHostedAI, DockerCompose, LLM, AIStack]
categories: ["AI", "Artificial Intelligence", "Machine Learning", "DevOps", "Open Source"]
image: "https://avatars.githubusercontent.com/u/5104323?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Self‑Hosted AI Stack with Docker Compose Offers Local LLMs and AI Services

A new self‑hosted AI stack that runs via Docker Compose was released, enabling users to run local large language models and a suite of AI services on a Linux server.

## 🔍 Overview
- Deploys a self‑hosted AI stack with Docker Compose.
- Includes local LLMs, chat, document parsing, embeddings, transcription, text‑to‑speech, and MCP tools.
- Powered by Ollama, LiteLLM, AnythingLLM and additional components.

## 🧩 How it works
- All services are auto‑configured on first start (zero‑config).
- Authentication is auto‑configured; AnythingLLM password protection is enabled by default.
- API services generate keys automatically.
- Optional Caddy overlay provides HTTPS with automatic TLS and binds direct HTTP ports to localhost.
- Flexible configuration via simple environment files for models, ports, providers, and API keys.

## ⚙️ Key details
- **Local‑first**: runs locally with optional external provider support via GatewayCrate.
- **GPU acceleration**: NVIDIA CUDA support for faster inference.
- **Lightweight stacks**: can operate with as little as ~4.5 GB RAM.
- **Memory recommendations**: at least 8 GB RAM for small models; 16 GB+ for larger 8B+ models.
- **Multi‑architecture**: linux/amd64 and linux/arm64.
- **Supported models**: llama3, qwen, mistral, and others.
- **Web UI**: password‑protected chat interface.
- **AI gateway**: Admin UI routes requests to InferCrate and over 100 providers.
- **Semantic search**: converts text to vectors for RAG.
- **Audio capabilities**:
  - Transcribes spoken audio to text.
  - Real‑time speech‑to‑text over WebSocket.
  - Converts text to natural‑sounding speech.
- **MCP tools**: filesystem, fetch, GitHub, search, databases available to AI clients.
- **Document conversion**: PDFs, DOCX, etc., to structured text/Markdown.

## 🚀 Availability
- **Requirements**: a Linux server (local or cloud) with Docker installed and at least 8 GB RAM.
- **Installation steps**:
  1. `git clone https://github.com/hwdsl2/self-hosted-ai-stack`
  2. `docker compose up -d`
  3. Pull a model, e.g., `docker exec ollama ollama_manage --pull llama3.2:3b`
  4. View LiteLLM API key with `docker exec litellm litellm_manage --showkey`

## 💡 Why it matters
- Provides a fully local, secure, and configurable AI environment without reliance on external services.
- Enables developers to experiment with LLMs, embeddings, and multimodal AI tools on modest hardware.


#SelfHostedAI #DockerCompose #LLM #AIStack

---

*Source: [hwdsl2/self-hosted-ai-stack](https://github.com/hwdsl2/self-hosted-ai-stack)*
