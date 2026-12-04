---
title: "Selfhost AI offers one-command installer for self-hosted AI stack"
slug: "selfhost-ai-offers-one-command-installer-for-self-hosted-ai-stack"
description: "Selfhost AI is a Docker Compose installer that deploys a private AI homelab consisting of 30+ open-source AI and automation tools on your own server using a single command."
date: 2026-12-04T22:07:22+05:30
tags: [SelfHosting, OpenSourceAI, Docker, LocalLLM, Automation]
categories: ["AI", "AI Infrastructure", "Self-Hosting", "Workflow Automation", "Open Source"]
image: "https://avatars.githubusercontent.com/u/11432603?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Selfhost AI offers one-command installer for self-hosted AI stack

Selfhost AI is a Docker Compose installer that deploys a private AI homelab consisting of 30+ open-source AI and automation tools on your own server using a single command.

## 🧩 How it works
- **One-command install**: An interactive wizard guides the setup, picks the services, generates every secret, and requires no manual configuration.
- **Automatic HTTPS**: Caddy acts as a reverse proxy with Let's Encrypt, putting all services behind automatic HTTPS. Services are reached only through Caddy, with an optional Cloudflare Tunnel.
- **Built-in monitoring**: Includes Grafana and Prometheus with an n8n workflow dashboard and ready-made alerts.
- **Production ready**: Features health checks, service dependencies, make doctor diagnostics, and updates that preserve settings.

## ⚙️ Key details
- **Requirements**: A VPS with a public IP running Ubuntu 24.04 LTS. Specifications vary by load: 4 GB RAM / 2 CPU for n8n and monitoring, or 20 GB RAM / 4 CPU / 60 GB disk for everything.
- **Domain setup**: Requires a domain and a wildcard DNS record A (*.yourdomain.com -> YOUR_SERVER_IP).
- **License**: Free and open source under the Apache 2.0 license, with no vendor lock-in.
- **Always installed**: Caddy, PostgreSQL, and Valkey (Redis-compatible).

## 📦 Included Components
| Component | Description |
| :--- | :--- |
| Ollama | Runs LLMs locally on CPU, NVIDIA, or AMD GPUs, including multi-GPU support. |
| Open WebUI | ChatGPT-like interface for local and API LLMs and n8n agents. |
| n8n | Workflow automation with 400+ integrations, queue mode, and an MCP server for AI IDEs. |
| Dify | AI application platform with LLMOps, RAG pipelines, and agent orchestration. |
| Letta | Agent server and SDK with persistent memory (formerly MemGPT). |
| ComfyUI | Node-based Stable Diffusion / Flux image generation UI. |
| Qdrant | Vector database for RAG engines. |
| Supabase | Backend service included in the stack. |
| Postiz | Social media scheduling and publishing. |
| WAHA | WhatsApp HTTP API using WEBJS, NOWEB, and GOWS engines. |

## 💡 Why it matters
- **Privacy**: Run LLMs locally with Ollama; your data stays on your server.
- **Alternative to SaaS**: Serves as a free, self-hosted alternative to Zapier, Make, and ChatGPT.
- **Automation**: n8n provides queue mode with scalable workers and 300+ optional community workflows.

#SelfHosting #OpenSourceAI #Docker #LocalLLM #Automation

---

*Source: [kossakovsky/selfhost-ai](https://github.com/kossakovsky/selfhost-ai)*
