---
title: "Hex Adds Local Voice Dictation and Multi-Model Support"
slug: "hex-adds-local-voice-dictation-and-multi-model-support"
description: "Hex has released an update to its local voice dictation software for Mac, Windows, and Linux. The new version expands model options, introduces experimental features in a Labs section, and clarifies..."
date: 2026-12-12T18:07:32+05:30
tags: [Hex, VoiceDictation, LocalAI, Transcription, Productivity]
categories: ["AI", "Speech Recognition", "Developer Tools", "Productivity", "Local AI"]
image: "https://avatars.githubusercontent.com/u/66570915?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Hex Adds Local Voice Dictation and Multi-Model Support

Hex has released an update to its local voice dictation software for Mac, Windows, and Linux. The new version expands model options, introduces experimental features in a Labs section, and clarifies the availability of stable and development builds.

## 🔍 Overview

Hex transcribes speech on the user's device and pastes text into the active application. It requires no internet connection after the initial download of a speech model. The interface now includes a Labs section at the bottom of the sidebar for experimental features.

## 🧩 How it works

Users can hold a specific key to dictate or set the shortcut mode to Tap to start and stop with a press. The transcribed text is inserted at the cursor position in the current app. Several workflow features are available:

- **Paste Again**: Option-Shift-V (macOS) or Ctrl-Alt-V (Windows/Linux) pastes the previous dictation.
- **History**: Dictations are kept and searchable for 7 days by default.
- **Output**: Runs dictations through user-selected steps, including word replacements, cleanups, custom scripts, and an optional OpenCode rewrite, with different steps available per app or website.
- **Vocabulary**: A list of names that Hex should recognize. Whisper and Qwen3-ASR models read this during transcription, while Parakeet models use it when Labs vocabulary help is enabled.
- **Annotate**: Records the screen while drawing and talking on macOS, Linux, and Windows (GNOME Wayland requires Labs Annotate on GNOME).
- **Meetings**: Records a call and writes a transcript on macOS, Windows, and Linux (off by default).
- **API**: An authenticated local API and TypeScript SDK allow transcription using the same model for external tools.

## ⚙️ Key details: Model Support

Hex downloads a model on the first run and transcribes locally thereafter. The English default is Parakeet Unified English, which writes while the user talks. Other languages start with a recommended model. The available models include:

| Model | Capabilities |
| :--- | :--- |
| Parakeet v3 | 25 European languages; auto-detects spoken language |
| Cohere Transcribe 2 | 14 languages; fewest wrong words; auto-detect; word timing |
| Whisper large-v3-turbo | Almost any language; reads user vocabulary |
| Qwen3-ASR 0.6B | Chinese and 29 more languages; reads user vocabulary |
| Nemotron 3.5 ASR | Writes while talking; 27 languages |
| Granite Speech 5.0 | IBM's model; 7 languages; includes punctuation |
| ivrit.ai Whisper | Hebrew |
| GigaAM v3 | Russian |
| NB-Whisper | Norwegian |
| KB-Whisper | Swedish |
| QwenCleo-ASR | Egyptian Arabic |
| Parakeet v2 | English |
| Underdog Bark 3.0 | English |

Users can also add their own GGUF model files via the "Add model file…" option in the picker.

## 🚀 Availability

- **Stable**: The current release.
- **Dev**: The newest build of `dev`, which updates itself from the dev channel.

#Hex #VoiceDictation #LocalAI #Transcription #Productivity

---

*Source: [anomalyco/hex](https://github.com/anomalyco/hex)*
