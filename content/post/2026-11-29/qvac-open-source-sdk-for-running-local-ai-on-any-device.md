---
title: "QVAC: Open-source SDK for running local AI on any device"
slug: "qvac-open-source-sdk-for-running-local-ai-on-any-device"
description: "QVAC, a new open-source local AI SDK, allows developers to run a comprehensive range of AI workloads on-device using open models, without requiring a cloud or third-party API keys."
date: 2026-11-29T22:08:58+05:30
tags: [LocalAI, OpenSource, QVAC, EdgeComputing, DeveloperTools]
categories: ["AI", "AI Development", "Open Source", "Software Engineering", "Edge AI"]
image: "https://avatars.githubusercontent.com/u/10565375?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# QVAC: Open-source SDK for running local AI on any device

QVAC, a new open-source local AI SDK, allows developers to run a comprehensive range of AI workloads on-device using open models, without requiring a cloud or third-party API keys.

## 🔍 Overview
QVAC is a cross-platform SDK for building local-first AI applications and systems in JavaScript/TypeScript and Python. It enables running Large Language Models (LLMs), speech, vision, and image/video generation on any device, ranging from consumer apps and embedded systems to on-premises deployments. The SDK bundles a self-contained worker and runtime, meaning the Python package does not require Node.js installation.

## ⚙️ Key Details
QVAC supports a wide array of AI capabilities through a single interface:

*   **Model Support**: GGUF models.
*   **Capabilities**: RAG, image, music, and video generation, and speech-to-text.
*   **Deployment**: Peer-to-peer (P2P) inference and serving local models to other AI tools.
*   **API**: An OpenAI-compatible HTTP server that acts as a local model provider, allowing connections to tools like OpenCode and OpenClaw.

## 🧩 How It Works
The SDK is designed to be local-first, keeping data local and allowing users to own the AI system entirely. Inference is optimized for commodity hardware to run offline. A key feature is peer-to-peer networking, which allows users to fetch AI models directly between peers, similar to how BitTorrent or IPFS function but for AI models. 

Installation and usage are straightforward:
*   **JavaScript/TypeScript**: Install via `npm i @qvac/sdk`. A quickstart script can be run to download a model and stream response tokens to the terminal.
*   **Python**: Install via `pip install tetherto-qvac-sdk`, which includes the QVAC worker and Bare runtime.

## 🚀 Availability
QVAC is available as a cross-platform SDK supporting a single codebase for five major operating systems:

| Operating System | Language Support |
| :--- | :--- |
| Linux | JavaScript/TypeScript, Python |
| macOS | JavaScript/TypeScript, Python |
| Windows | JavaScript/TypeScript, Python |
| Android | JavaScript/TypeScript, Python |
| iOS | JavaScript/TypeScript, Python |

#LocalAI #OpenSource #QVAC #EdgeComputing #DeveloperTools

---

*Source: [tetherto/qvac](https://github.com/tetherto/qvac)*
