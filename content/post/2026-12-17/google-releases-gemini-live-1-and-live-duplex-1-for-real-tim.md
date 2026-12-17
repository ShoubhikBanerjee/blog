---
title: "Google Releases Gemini Live 1 and Live Duplex 1 for Real-Time Voice"
slug: "google-releases-gemini-live-1-and-live-duplex-1-for-real-time-voice"
description: "Google has introduced Gemini Live 1 and Gemini Live Duplex 1, two new models designed to push the frontier of natural, real-time audio and video conversation. Both models are built on an upgraded..."
date: 2026-12-17T12:07:32+05:30
tags: [Gemini, RealTimeAI, VoiceAgents, FullDuplex, Multimodal]
categories: ["AI", "Natural Language Processing", "Multimodal AI", "Voice Interfaces", "Machine Learning"]
image: "https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-live-duplex-1-and-gemini-live-1-bundle.width-1300_xoCI79j.png"
author: "Shoubhik Banerjee"
draft: false
---

# Google Releases Gemini Live 1 and Live Duplex 1 for Real-Time Voice

Google has introduced Gemini Live 1 and Gemini Live Duplex 1, two new models designed to push the frontier of natural, real-time audio and video conversation. Both models are built on an upgraded foundation from the Gemini 4 Live model, featuring warmer, more natural, and expressive voices alongside real-time video and screen understanding.

## 🧩 Model Capabilities

The two new models serve distinct purposes within Google's real-time dialogue ecosystem:

*   **Gemini Live 1:** A next-generation, production-grade model designed to power voice agents at global scale. It supports 70+ languages and 2000+ voices, with upgrades in multilingual task completion and smoother narration during multi-step tool executions.
*   **Gemini Live Duplex 1:** The first full-duplex model capable of seeing, listening, and talking simultaneously. It functions as a real-time collaborator that actively listens, chimes in, and reacts live to user inputs. Primarily optimized for English, it still supports 2000+ voices.

## ⚙️ Technical Architecture

Under the hood, Gemini Live Duplex 1 weaves incoming audio, live video, and its own speech into a single continuous stream. This architecture allows the model to keep watching the environment even while it is speaking, without slowing down. While both Gemini Live models can see the user's camera and screen when granted access, the Duplex version maintains visual awareness during its own verbal responses, enabling real-time reactions to shared content.

## 💡 Performance Benchmarks

Both models have achieved top rankings across several industry-standard evaluations:

| Model | Benchmark / Leaderboard | Result |
| :--- | :--- | :--- |
| Gemini Live Duplex 1 | Artificial Analysis Speech-to-Speech Index | #1 overall |
| Gemini Live 1 | Artificial Analysis Speech-to-Speech Index | #3 overall |
| Gemini Live Duplex 1 | Full-Duplex-Bench v1.5 | 88.4% average |
| Both | Hume’s Real World VoiceEQ | Leading position |

Gemini Live Duplex 1 also sets a new bar on the Pareto frontier of conversational quality and task completion, pairing top human preference with strong task accuracy. To further evaluate these capabilities, Google introduced LiveAV-Bench, a new benchmark specifically built to test whether spoken turn-taking and interruption handling hold up while live video is streaming. It also measures real-time visual Q&A, screen understanding, and the avoidance of visual hallucinations as scenes change.

## ⚙️ Cost Optimization

Both models support implicit context caching, which provides a 95% discount on cached input tokens. This feature is designed to lower costs for long, multi-turn voice agent sessions.

## 🚀 Availability

Starting today, developers can try Gemini Live 1 and Gemini Live Duplex 1 in Google AI Studio and build with them via the Live Interactions API. Gemini Live 1 is also available across Gemini Live on mobile within the Gemini app.

![figure](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-live-duplex-1-gemini-live.width-1200.format-webp.webp)

![figure](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-live-duplex-1__benchmark_.width-1200.format-webp.webp)

#Gemini #RealTimeAI #VoiceAgents #FullDuplex #Multimodal

---

*Source: [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)*
