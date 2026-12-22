---
title: "cross-app-local-ai brings on-device AI to macOS apps via a hotkey"
slug: "cross-app-local-ai-brings-on-device-ai-to-macos-apps-via-a-hotkey"
description: "cross-app-local-ai is an open source native macOS application that brings text generation, speech‑to‑text (STT), and text‑to‑speech (TTS) to macOS applications that support Accessibility APIs or..."
date: 2026-12-22T06:20:21+05:30
tags: [macOS, AI, OpenSource, LLM, TTS]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Software Development"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/14/ML-21155-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# cross-app-local-ai brings on-device AI to macOS apps via a hotkey

cross-app-local-ai is an open source native macOS application that brings text generation, speech‑to‑text (STT), and text‑to‑speech (TTS) to macOS applications that support Accessibility APIs or clipboard access, all through a single hotkey.

## 🔍 Overview

- cross-app-local-ai is an open source native macOS application that brings text generation, speech‑to‑text (STT), and text‑to‑speech (TTS) to macOS applications that support Accessibility APIs or clipboard access, all through a single hotkey.

## 🧩 How it works

- Runs as a macOS menu bar application.
- Press a hotkey, and a floating overlay appears above your current application.
- The overlay interacts with the active app via Accessibility APIs or clipboard.
- A per‑app memory system learns writing preferences over time and applies them automatically on future interactions.

## ⚙️ Key details

- Hotkeys:
  - **Option+Space** (text refinement): captures selected text, sends it through a context‑aware LLM pipeline, displays refined result.
  - **Cmd+Shift+Z** (voice input): push‑to‑talk dictation; hold to record, release to transcribe using WhisperKit on the Neural Engine.
  - **Cmd+Shift+X** (read aloud): speaks selected text using Kokoro‑82M neural TTS with word‑level highlighting synced to audio.
- All three AI capabilities can run entirely on‑device.
- Cloud inference through Amazon Bedrock is opt‑in.
- LLM pipeline does more than blind text rewriting; for browsers it reads the window title to identify web apps; native apps match by bundle ID.
- The system maintains per‑app memory; every 4 hours the LLM analyzes recent interaction history for each app and produces a prose summary of writing preferences (capped at 1,500 characters). User‑defined rules take explicit precedence.
- Requires macOS 15 (Sequoia) or later, Apple Silicon Mac (M1 or later) with 8 GB RAM minimum (16 GB recommended for quality‑tier models), ~4 GB free disk space for default models.
- Accessibility permission required.

## 🚀 Availability

- Project is available on GitHub under an open source license.

#macOS #AI #OpenSource #LLM #TTS

---

*Source: [Open source local AI for text, speech, and LLMs with memory on macOS | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/open-source-local-ai-for-text-speech-and-llms-with-memory-on-macos/)*
