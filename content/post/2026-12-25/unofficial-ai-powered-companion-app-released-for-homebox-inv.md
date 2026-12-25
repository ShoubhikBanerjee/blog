---
title: "Unofficial AI-Powered Companion App Released for Homebox Inventory Management"
slug: "unofficial-ai-powered-companion-app-released-for-homebox-inventory-management"
description: "An unofficial third-party AI companion app has been developed for Homebox inventory management, enabling users to catalog physical items directly into their Homebox instance using photos."
date: 2026-12-25T18:09:01+05:30
tags: [Homebox, OpenAI, ComputerVision, SelfHosted, LiteLLM]
categories: ["AI", "Computer Vision", "Home Automation", "Open Source Software"]
image: "https://avatars.githubusercontent.com/u/62809117?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Unofficial AI-Powered Companion App Released for Homebox Inventory Management

An unofficial third-party AI companion app has been developed for Homebox inventory management, enabling users to catalog physical items directly into their Homebox instance using photos.

## 🔍 Overview

The companion is not affiliated with the Homebox project. It is designed to quickly inventory a room, shelf, or collection. In addition to visual processing, users can interact with an AI Chat feature to manage inventory, locate items, or update details.

## 🧩 How It Works

The application follows a six-step workflow to process and store items:

| Step | Description |
| --- | --- |
| Connect | Enter directly with a configured Homebox API key, or use existing Homebox credentials when no key is configured. |
| Select Location | Browse the location tree, search, or scan a Homebox QR code. |
| Capture Photos | Take or upload photos of items (supports multiple photos per item). |
| AI Detection | AI vision (via LiteLLM) identifies items, quantities, and metadata. |
| Review & Edit | Adjust AI suggestions or ask AI to correct mistakes. |
| Submit | Items are created in the Homebox inventory with photos attached. |

## ⚙️ Model Benchmarks and AI Setup

The app uses the LiteLLM Python library to connect to AI providers. In the default configuration, users only need an OpenAI API key; no local AI model is required, though other providers are considered experimental.

Benchmark testing evaluated 100 API calls per model using 3 test images with extended field extraction. Testing reflected OpenAI live API prices as of 2026-09-21 and factored in automatic prompt caching (54–66% of input tokens cached). All tested models achieved zero errors and comparable detection on the tested inventory classification tasks:

- **GPT-5.6 Luna**: Recommended model; measured as the cheapest at $0.019 per 100 items with `reasoning_effort=none`.
- **GPT-5.4 Nano**: Fastest option (~1.9s), noted as a good budget option ($0.20 | $1.25 | $0.024).
- **GPT-5.4 Mini**: Higher cost option (~2.0s, $0.75 | $4.50 | $0.076).

## 🚀 Deployment and Requirements

Deployment utilizes Docker and requires specific client and network configurations:

- **Docker Image**: Available as `ghcr.io/duelion/homebox-companion:latest`, built for both `linux/amd64` and `linux/arm64` (Raspberry Pi) architectures.
- **Web Access**: Runs locally at `http://localhost:8000`.
- **Browser Support**: Requires Safari 16.4+, Chrome/Edge 111+, or Firefox 128+.
- **Authentication**: Direct entry without a login screen can be achieved by creating a key under Homebox → Profile → API Keys and copying the one-time token.
- **Networking**: On Docker Desktop, use `http://host.docker.internal:PORT` to reach Homebox on the host. If running in a separate Compose service, both services must share the same Docker network (e.g., using `http://homebox:7745`).
- **Data Persistence**: Mount `/app/data` to retain AI model profiles, custom fields, and field preferences across container replacements.

#Homebox #OpenAI #ComputerVision #SelfHosted #LiteLLM

---

*Source: [Duelion/homebox-companion](https://github.com/Duelion/homebox-companion)*
