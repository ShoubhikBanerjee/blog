---
title: "Skyfall: Local-First macOS AI Agent Powered by Gemma and Apple Core AI"
slug: "skyfall-local-first-macos-ai-agent-powered-by-gemma-and-apple-core-ai"
description: "Apple’s new local‑first macOS AI agent, Skyfall, uses Gemma and Apple Core AI to understand your screen and propose actions without sending data to the cloud."
date: 2026-12-26T18:06:42+05:30
tags: [macOS, AIAgents, LocalAI, Gemma, AppleCoreAI]
categories: ["AI", "Machine Learning", "AI Agents", "Computer Vision", "Software Development"]
image: "https://avatars.githubusercontent.com/u/1215063?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Skyfall: Local-First macOS AI Agent Powered by Gemma and Apple Core AI

Apple’s new local‑first macOS AI agent, Skyfall, uses Gemma and Apple Core AI to understand your screen and propose actions without sending data to the cloud.

## 🔍 Overview

- Skyfall reads the screen, plans locally, and shows you the next action.
- It is alpha software running on nightly builds of LiteRT‑LM and its Apple Core AI support.
- Expect bugs, wrong actions, and breaking changes.
- Skyfall clicks and types for real in the apps you allow, but you can choose 'Just Show Me' for actions you can’t afford to lose.

## 🧩 How it Works

- Planning and screen understanding run on the Apple Neural Engine through LiteRT‑LM and Gemma 4 E2B.
- Vision grounding helps with controls the accessibility tree cannot expose.
- Speech uses Parakeet TDT with Silero VAD, or Apple’s SpeechAnalyzer.
- Run planning and screen understanding through models installed on the Mac; no hosted inference.
- Keep screen frames, prompts, transcripts and action logs on the Mac.
- Never call a hosted model API or accept a non‑loopback inference endpoint.
- Ask before acting: no mouse or keyboard event reaches an app the user has not allowed, and only a physical click or a spoken yes allows one.
- Keep a global stop shortcut, and confirm irreversible actions.
- The first time Skyfall wants to act in an app, it asks: Allow Once, Always Allow or Just Show Me.
- After each action it looks at the screen again and plans the next step, until the request is finished.
- Rules answer what they can before the model is asked.

## ⚙️ Key Details

- Skyfall lives in the menu bar.
- Exact versions are pinned in `config/runtime.lock`.
- Model downloads may use the internet, but once downloaded inference is local.
- Skyfall never sends model inputs to a hosted service.
- `scripts/build_app.sh --release` assembles and signs `build/Skyfall.app`: a menu‑bar extra with two non‑activating panels, a settings window, and an onboarding window.
- Only selected files download; Settings › Models downloads, resumes or removes each model later.
- Downloads use URLs and SHA‑256 hashes pinned in `config/models.lock`, with resume, checksum verification and disk‑space checks.

## 🚀 Availability

- Skyfall is alpha; it runs on nightly builds, not stable releases.
- Expect bugs and breaking changes.

#macOS #AIAgents #LocalAI #Gemma #AppleCoreAI

---

*Source: [PycKamil/skyfall](https://github.com/PycKamil/skyfall)*
