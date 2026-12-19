---
title: "OpenAI Releases GPT-Live-1.2 with Full-Duplex Audio and Video Capabilities"
slug: "openai-releases-gpt-live-1-2-with-full-duplex-audio-and-video-capabilities"
description: "OpenAI has introduced GPT-Live-1.2, extending its full-duplex audio architecture to support integrated video processing."
date: 2026-12-19T18:07:37+05:30
tags: [OpenAI, GPTLive, ArtificialIntelligence, MultimodalAI]
categories: ["AI", "Artificial Intelligence", "Machine Learning", "AI Agents"]
image: "https://latent.space/og/card/post/ainews-gpt-live-1-2/b6828099751af8362e907b9db563d8493a38eb2c339b7099910d29fe4caede3b.png"
author: "Shoubhik Banerjee"
draft: false
---

# OpenAI Releases GPT-Live-1.2 with Full-Duplex Audio and Video Capabilities

OpenAI has introduced GPT-Live-1.2, extending its full-duplex audio architecture to support integrated video processing.

## 🧩 How it works

GPT-Live-1.2 utilizes a frontend capable of seeing, listening, and speaking, which can delegate tasks to a backend reasoning model. The system operates as follows:

* The model makes decisions multiple times per second on whether to speak, continue listening, or pause.
* The backend remains active and processes tasks during conversational interruptions.
* Developers can utilize a speech_eagerness setting to adjust how readily the model intervenes.
* Delegation can be triggered by the model based on visual input even while the user is silent.
* In Responses mode, requests can include up to 8 sampled video frames and 15 seconds of recent user audio.

## ⚙️ Key details

* The system handles context management through session thresholds. At 90% of the 128K context window, a replacement voice engine is initialized with up to 8,192 tokens of conversation history.
* Pricing is set at $3/hour for audio, $4.20/hour for video-enabled sessions, and $1.20/hour for standby mode.
* Standby configurations can be set to trigger after 5 to 60 seconds of inactivity.
* Backend reasoning and tool calls are billed separately.

## 🚀 Availability

* GPT-Live-1.2 is currently available as part of the broader rollout of OpenAI's live model architecture, which includes the GPT-Live course for developers.

![figure](https://latent.space/brand/portraits/openai.webp)

#OpenAI #GPTLive #ArtificialIntelligence #MultimodalAI

---

*Source: [Live Duplex AI from OpenAI, Google, and Thinking Machines, under minimum wage! Plus: Atlassian CEO pod — Latent Space](https://latent.space/p/ainews-gpt-live-1-2/)*
