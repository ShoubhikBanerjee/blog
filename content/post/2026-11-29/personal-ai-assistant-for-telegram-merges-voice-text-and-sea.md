---
title: "Personal AI Assistant for Telegram Merges Voice, Text, and Search with SQLite FTS5 and LLMs"
slug: "personal-ai-assistant-for-telegram-merges-voice-text-and-search-with-sqlite-fts5-and-llms"
description: "A new personal AI assistant for Telegram combines a userbot and control bot with voice understanding and free text capabilities. The system uses Telethon (Userbot) to mirror all messages into a local..."
date: 2026-11-29T06:09:26+05:30
tags: [AIassistant, Telegram, SQLite, LLM, Qdrant, Whisper]
categories: ["AI", "AI Agents", "Natural Language Processing", "Database Systems", "Messaging Platforms"]
image: "https://avatars.githubusercontent.com/u/192038783?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Personal AI Assistant for Telegram Merges Voice, Text, and Search with SQLite FTS5 and LLMs

A new personal AI assistant for Telegram combines a userbot and control bot with voice understanding and free text capabilities. The system uses Telethon (Userbot) to mirror all messages into a local SQLite database and auto-reply when offline. The Control bot (aiogram) processes commands and natural language input through an LLM agent, operating only for the owner (OWNER_TELEGRAM_ID). Sensitive credentials are stored in an encrypted SQLite database using Fernet. The assistant supports English, Russian, Ukrainian, and Simplified Chinese, with language selection in /settings. Any outgoing message requires inline confirmation. Full-text search is powered by SQLite FTS5, offering prefix matching without stemming, with extra substring search for Chinese. When an LLM key is configured and a chat is indexed via /index <name>, semantic vector search from Qdrant merges with FTS5 results via reciprocal rank fusion. Background tasks run under a supervisor that restarts failed tasks with increasing delays.

#AIassistant #Telegram #SQLite #LLM #Qdrant #Whisper

---

*Source: [Magerko/TelegramHelper](https://github.com/Magerko/TelegramHelper)*
