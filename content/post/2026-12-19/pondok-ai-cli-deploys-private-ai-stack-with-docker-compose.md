---
title: "pondok-ai CLI deploys private AI stack with Docker Compose"
slug: "pondok-ai-cli-deploys-private-ai-stack-with-docker-compose"
description: "The `pondok-ai` CLI, formerly published as `local-ai-stack`, now boots a complete, private AI environment on your own machine with a single command. It generates a Docker Compose stack tailored to..."
date: 2026-12-19T18:07:37+05:30
tags: [Ollama, LocalLLM, Docker, OpenSource, AIInfrastructure]
categories: ["AI", "Large Language Models", "DevOps", "Open Source Software", "Generative AI"]
image: "https://avatars.githubusercontent.com/u/129738392?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# pondok-ai CLI deploys private AI stack with Docker Compose

The `pondok-ai` CLI, formerly published as `local-ai-stack`, now boots a complete, private AI environment on your own machine with a single command. It generates a Docker Compose stack tailored to your hardware, integrating local LLMs, a chat UI, vector search, and an OpenAI-compatible API.

## 🧩 How it works
The tool manages the lifecycle of your private AI setup through several key mechanisms:

*   **Hardware Detection:** It detects your OS, architecture, RAM, disk, and GPU (supporting Apple Metal and NVIDIA CUDA) to recommend presets and models that fit.
*   **Automatic Deployment:** It starts the stack with health checks and manages models. On a Mac with native Ollama, the `up` command also starts Ollama if it is not running.
*   **Model Management:** It pulls, lists, inspects, and removes models while performing RAM and disk safety checks before each download. If no model is installed, `up` identifies which one fits your available memory.
*   **Diagnostics and Backup:** The `pondok-ai doctor` command checks the Docker daemon, ports, RAM, disk, and GPU. You can back up and restore configs and data volumes using SHA-256 integrity checks.

## ⚙️ Key details
The environment is designed for privacy and flexibility, with prompts, chats, and embeddings processed locally on your hardware.

| Feature | Description |
| :--- | :--- |
| Presets | Scale from `minimal` (lightweight chat UI) to `standard` (RAG stack) or `full` (automation pipeline). |
| API Compatibility | Point OpenAI SDKs or LangChain at `http://localhost:8000/v1` without rewriting code. |
| Shared Access | `pondok-ai share` turns one machine into a private ChatGPT for a classroom or office, allowing users on the same Wi-Fi to log in via a QR code. |
| Model Recommendations | Suggests models that answer well in Bahasa Indonesia, including Gemma 3, Qwen 2.5, Aya Expanse, and BGE-M3. |

## 🚀 Availability
The package requires Node.js 22 or later, Docker, and Docker Compose v2. The first start includes a pre-flight memory and disk check and can take a few minutes while Open WebUI downloads its support models. While local inference is offline, pulling container images and model weights the first time requires an internet connection.

#Ollama #LocalLLM #Docker #OpenSource #AIInfrastructure

---

*Source: [rasidi3112/pondok-ai](https://github.com/rasidi3112/pondok-ai)*
