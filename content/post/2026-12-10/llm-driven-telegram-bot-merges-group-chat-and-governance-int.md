---
title: "LLM-Driven Telegram Bot Merges Group Chat and Governance into One Pipeline"
slug: "llm-driven-telegram-bot-merges-group-chat-and-governance-into-one-pipeline"
description: "A large-model-driven Telegram group chat bot now combines 'chat companionship' and 'group governance' into a single message pipeline, allowing it to participate naturally in group conversations, call..."
date: 2026-12-10T18:17:30+05:30
tags: [Telegram, AIAgents, LLM, GroupModeration, LiteLLM]
categories: ["AI", "AI Agents", "Natural Language Processing", "Chatbots", "Content Moderation"]
image: "https://avatars.githubusercontent.com/u/60058434?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# LLM-Driven Telegram Bot Merges Group Chat and Governance into One Pipeline

A large-model-driven Telegram group chat bot now combines "chat companionship" and "group governance" into a single message pipeline, allowing it to participate naturally in group conversations, call skills to look up information, and simultaneously handle content moderation, entry verification, flood protection, and democratic vote-banning.

## 🔍 Overview

The bot runs entirely through Telegram, with all runtime configuration completed visually inside a Telegram Mini App. It integrates a Doubao TTS voice synthesis engine and supports three voice modes. Sticker behavior is learned per group and matched semantically before sending. Secrets are encrypted in a database; the `.env` file retains only boot-level items.

## 🧩 How It Works

The message pipeline is split into discrete stages, each handled independently:

- **Update deduplication + persistent inbox** – webhook crashes do not lose updates.
- **Global ban interception** – outer middleware; a hit deletes the message and bans the sender.
- **Verification gate** – if an incomplete verification record exists, the message is deleted immediately.
- **Member list maintenance** – feeds the daily automatic patrol.
- **Content moderation** – three-level detection (keyword / regex / LLM) with confidence scoring.
- **Admin intent routing** – routes management commands (`manage_intent`).
- **Decision model** – an independent model judges whether the bot should speak: it must respond when @-mentioned or replied to, and stays silent during peer-to-peer chatter to avoid flooding.
- **Reply flow** – the main model selects and calls skills via a tool-calling loop.
- **Sticker decision module** – independently decides whether to send a sticker.
- **Output** – streaming edit plus category-based auto-delete or inline delete button.

## ⚙️ Key Details

**Model routing (LiteLLM)**

The bot connects to OpenAI, Anthropic, Gemini, or any OpenAI-compatible gateway through LiteLLM. Six role slots—each independently selected with a fallback chain for automatic degradation—are:

| Role | Function |
|------|----------|
| main | General conversation and skill tool-calling |
| decision | Determines whether the bot should respond |
| moderation | Content-moderation judgments |
| vision | Image / media understanding |
| compress | Context compression |
| embed | Embedding generation for retrieval |

**Moderation rules**

- Three rule types: keyword, regex, and LLM semantic.
- Each rule is independently configured with a `warn`, `delete`, or `ban` action, graded by confidence.
- Messages from other bots also enter moderation; after 5 clean messages the sender is auto-whitelisted; violations trigger deletion and a warning count.

**Entry and patrol**

- New members are muted first, then must complete Cloudflare Turnstile and/or hCaptcha (dual verification supported) in the Telegram Mini App before permissions are restored.
- At entry and during daily patrols, nicknames, usernames, and bios are checked against group rules; a hit places the user on a global ban list.
- A scheduled daily batch review (default 04:30, 500 members per batch) mutes violators and opens a human inquiry.

**Flood protection**

- A default threshold of 8 joins within 60 seconds triggers an automatic group lock, traces recent joiners for inquiry, and unlocks when the lock period expires.

**Vote-ban and admin tools**

- Replying to a harassment message with `/voteban` starts a vote; reaching the threshold bans the user. Admins may terminate the vote early or ban directly. All actions are written to an audit ledger.
- `@admin` sends a real @-mention to the administrator, with configurable cooldown and per-group target specification.

**Per-group messaging**

- Keyword-triggered replies (contains / exact / regex) and scheduled group broadcasts (daily or fixed-interval) both support custom inline buttons and auto-pin.
- Full `ChatPermissions` editing is available, with scheduled permission periods that can span midnight, target specific weekdays, and carry priority levels.

**Skills and retrieval**

- The main model autonomously calls 14 skills via function calling, including web search, web scraping, music, film/TV info, Bilibili/Weibo, and mihomo & RouterOS official documentation.
- Per-group context: the most recent 500 messages form a hot window; a 7-day raw archive is indexed with SQLite FTS5/BM25 and vector recall, preserving sender, timestamp, reply chain, Telegram message ID, and media metadata.

## 💡 Why It Matters

By unifying conversational AI and group-administration duties in one pipeline, the bot reduces the operational overhead of running a large Telegram group. The decision-model gate prevents the common problem of LLM bots flooding a channel, while the layered moderation (keyword → regex → LLM) and confidence-graded actions give administrators fine-grained control without sacrificing automation.

#Telegram #AIAgents #LLM #GroupModeration #LiteLLM

---

*Source: [Hamster-Prime/Smart_Group_Bot](https://github.com/Hamster-Prime/Smart_Group_Bot)*
