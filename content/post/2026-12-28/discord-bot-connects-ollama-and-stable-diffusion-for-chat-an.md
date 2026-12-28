---
title: "Discord Bot Connects Ollama and Stable Diffusion for Chat and Image Generation"
slug: "discord-bot-connects-ollama-and-stable-diffusion-for-chat-and-image-generation"
description: "A new Discord bot lets users chat with Ollama and AUTOMATIC1111 Stable Diffusion."
date: 2026-12-28T06:07:33+05:30
tags: [DiscordBot, Ollama, StableDiffusion, AIChat, VisionModels]
categories: ["AI", "Machine Learning", "AI Agents", "Discord Bots", "Stable Diffusion"]
image: "https://avatars.githubusercontent.com/u/46965900?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Discord Bot Connects Ollama and Stable Diffusion for Chat and Image Generation

A new Discord bot lets users chat with Ollama and AUTOMATIC1111 Stable Diffusion.

## 🔍 Overview
- Interacts with Ollama models via slash commands.
- Supports chat, text generation, image generation, and vision.
- Stores per‑user conversation history in an SQLite database.
- Provides a stop button that only the command initiator can press.
- Shows model statistics after each response.

## 🧩 How it Works
- Install at least Node.js v22.13 and pnpm v12 or newer.
- Pull a model such as `orca` or `llama2` with `ollama pull`.
- Start the Ollama server using `ollama serve`.
- Deploy the bot, configuring:
  - A comma‑separated list of Ollama server URLs.
  - Comma‑separated channel IDs or leave empty for all channels.
  - Optional vision models (`llava`, `qwen2.5vl`) with the `model` option.

## ⚙️ Key Details
- Bot uses slash commands only; no privileged gateway intents needed.
- Enable the following Discord permissions:
  - Send Messages
  - Read Messages/View Channels
  - Read Message History
- Retrieve the bot token from **Application → Bot → Token**; never share it.
- History is kept in `CHAT_HISTORY_DB` (default `./data/chat-history.db`).
- Each user’s last 50 messages per channel are stored; `/clearhistory` removes them.
- A red Stop button appears while a command runs; pressing it cancels the request.
- If the request is stopped, the partial text is not saved.
- `/text2img` can interrupt only after AUTOMATIC1111 reports it as rendering; requires AUTOMATIC1111 1.8+ started without `--nowebui`.
- Server concurrency: one request per server; queued requests wait first‑come‑first‑served.
- Requests exceeding `SERVER_WAIT_TIMEOUT` (default 60 s) are turned down.
- `SLOWMODE_DELAY` can enable per‑user slow mode for `/chat` and `/generate`.
- Image handling:
  - `/chat` has an optional `image` flag; `/generate` reads image attachments.
  - Vision models must be installed; otherwise the bot lists available vision models.
  - Images are sent only when the chosen model can read them and are noted in history as `[image: file.png]`.
- Configuration variables:
  - `IMAGE_INPUT` controls whether image support is enabled (`auto`, `true`, `false`).
  - `MAX_IMAGE_SIZE_MB` defaults to 10 MB.
  - `SHOW_STATS=false` hides the response statistics buttons.

## 🚀 Availability
- Requires Node.js ≥ 22.13 and pnpm ≥ 12.
- AUTOMATIC1111 Stable Diffusion 1.8+ is needed for image generation.
- Start the web UI API with `./webui.sh --api --listen`.
- The bot runs from the folder containing the data directory.

## 💡 Why it Matters
- Keeps individual chat histories across restarts.
- Offers a real‑time stop feature to reclaim server resources.
- Provides detailed statistics for each response, useful for monitoring usage.
- Supports vision models, expanding the bot’s capabilities to multimodal interactions.


#DiscordBot #Ollama #StableDiffusion #AIChat #VisionModels

---

*Source: [238SAMIxD/discord-ai-bot](https://github.com/238SAMIxD/discord-ai-bot)*
