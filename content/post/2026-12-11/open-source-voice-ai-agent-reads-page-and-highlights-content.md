---
title: "Open‑Source Voice AI Agent Reads Page and Highlights Content"
slug: "opensource-voice-ai-agent-reads-page-and-highlights-content"
description: "A new open‑source voice AI agent lets a single page tag enable voice interaction, reading and highlighting the page without a backend."
date: 2026-12-11T12:10:48+05:30
tags: [VoiceAI, OpenSource, WebComponents, GeminiLive]
categories: ["AI", "Machine Learning", "AI Agents", "Web Development"]
image: "https://avatars.githubusercontent.com/u/3485075?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Open‑Source Voice AI Agent Reads Page and Highlights Content

A new open‑source voice AI agent lets a single page tag enable voice interaction, reading and highlighting the page without a backend.

## 🔍 Overview
- One tag added to a page triggers the agent; no backend needed.
- Visitors can ask about the tag by voice.
- Agent reads the page content before answering.

## 🧩 How it works
- Agent reads text, headings, and images on the page before the first question.
- When answering, it speaks aloud, scrolls to, and highlights the relevant section or image.
- It can be interrupted; upon interruption it stops listening.
- On‑device mode uses Chrome’s Prompt API and Web Speech, with optional Kokoro neural voice.
- Cloud mode uses Gemini Live API over WebSocket; no server or API key required, but can supply your own key via a small Hono token server.

## ⚙️ Key details
| Engine | Implementation | Highlights | Interruption Plugin |
|--------|----------------|------------|---------------------|
| On‑device | Chrome Prompt API + Web Speech, optional Kokoro neural voice | Scrolls & highlights | Silero VAD (optional) |
| Cloud | Gemini Live API over WebSocket | Scrolls & highlights | Silero VAD (optional) |

- Drop‑in Web Component with ready‑made UI works with both engines.
- Shared types, page understanding, and highlights – no engine, no UI.

## 🚀 Availability
- Requires Chrome 148+ with built‑in Gemini Nano via Prompt API.
- Requires Node.js 22+ and pnpm 10+ for setup.
- Demo page in `demo/` folder can be interacted with on‑device.
- Token server can be run locally for self‑hosted Gemini API key.
- No server or API key required for default use; optional self‑hosted token server available.

#VoiceAI #OpenSource #WebComponents #GeminiLive

---

*Source: [luixaviles/ariontalk](https://github.com/luixaviles/ariontalk)*
