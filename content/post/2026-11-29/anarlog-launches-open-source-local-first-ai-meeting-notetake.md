---
title: "Anarlog Launches Open-Source Local-First AI Meeting Notetaker"
slug: "anarlog-launches-open-source-local-first-ai-meeting-notetaker"
description: "Anarlog is a new open-source, local-first AI notepad designed for private meetings. It offers a bot-free experience with local SQLite storage, serving as a native Rust/GUI alternative to Granola, and..."
date: 2026-11-29T06:09:26+05:30
tags: [AI, OpenSource, Privacy, MeetingNotes, LocalFirst]
categories: ["AI", "Artificial Intelligence", "Open Source Software", "Productivity Tools", "Privacy and Security"]
image: "https://avatars.githubusercontent.com/u/142983232?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Anarlog Launches Open-Source Local-First AI Meeting Notetaker

Anarlog is a new open-source, local-first AI notepad designed for private meetings. It offers a bot-free experience with local SQLite storage, serving as a native Rust/GUI alternative to Granola, and is MIT-licensed for community maintenance.

## 📸 Key Features

- **Bot-free**: No bot joins your call; anarlog captures audio directly on your device.
- **Local Processing**: Transcriptions run on-device with supported Macs using built-in models.
- **Data Control**: Sessions, notes, and transcripts live in local SQLite; recordings and attachments are plain local files.
- **Privacy-Focused**: Nothing appears in the participant list, and no recordings originate from inside the meeting.

## ⚙️ Configuration & Providers

| Component | Description |
|-----------|-------------|
| **BYOK** | Bring Your Own AI — use a supported hosted provider, your own API key, or an OpenAI-compatible local server such as Ollama, LM Studio, or Unsloth. |
| **Transcription** | Managed Pro (Cloud) prefers Soniox 5 for live and batch transcription, with eligible fallbacks based on language and mode. |
| **Intelligence** | Managed Auto uses the latest Claude Sonnet alias through OpenRouter. |

- Transcription and language model are kept separate, allowing independent changes.
- Cloud is opt-in, not required — Hosted AI, encrypted CloudSync, and sharing exist when wanted.

## 🔧 How It Works

- Open-source community application remains open-source, MIT-licensed, and maintained.
- Source-visible enterprise components are commercially licensed.
- The active provider and model are always visible under Settings → Transcription and Settings → Intelligence.

## 🚀 Availability

- Download Anarlog for macOS, Windows, or Linux.
- Open it and join a meeting.
- Generate a note, edit it like a document, and export Markdown when needed.
- Optional: connect an LLM pro.

#AI #OpenSource #Privacy #MeetingNotes #LocalFirst

---

*Source: [fastrepl/anarlog](https://github.com/fastrepl/anarlog)*
