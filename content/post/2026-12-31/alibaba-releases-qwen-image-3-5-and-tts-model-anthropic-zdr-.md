---
title: "Alibaba Releases Qwen-Image-3.5 and TTS Model; Anthropic ZDR and Privacy Backlash"
slug: "alibaba-releases-qwen-image-3-5-and-tts-model-anthropic-zdr-and-privacy-backlash"
description: "Alibaba released a new unified image model and a top-ranked text-to-speech system, while simultaneously facing significant community backlash over privacy changes and refusal triggers. Moonshot also..."
date: 2026-12-31T22:07:16+05:30
tags: [Alibaba, QwenImage35, Moonshot, Kimi, Anthropic, AI]
categories: ["AI", "Machine Learning", "AI Models", "Computer Vision", "Data Privacy"]
image: "https://latent.space/og/card/post/ainews-alibaba-ships-the-3-image-model-and-the-1-tts-model-qwen-image-3-5-and-qwen-audio-4-but-no-lo/cea614c29070c45c73d70abf3b05ba65db972ad7a6cfaeba514dae5757f6b6cb.png"
author: "Shoubhik Banerjee"
draft: false
---

# Alibaba Releases Qwen-Image-3.5 and TTS Model; Anthropic ZDR and Privacy Backlash

## 🔍 Overview

Alibaba released a new unified image model and a top-ranked text-to-speech system, while simultaneously facing significant community backlash over privacy changes and refusal triggers. Moonshot also launched a high-performance open-weight model.

## 🖼️ Alibaba: Qwen-Image-3.5

Alibaba released a unified text-to-image, image-to-image, and multi-turn editing model that claims pixel-level stability across 100+ edit rounds. The model supports fusion of up to 10 reference images, native 4-channel RGBA transparency, multilingual rendering, and output resolutions up to 4.2 megapixels across 1:8 to 8:1 aspect ratios.

On the Arena platform, Qwen-Image-3.5 debuted tied for #3 in Image Edit (1,481 pts) and #4 in Multi Image Edit (1,476 pts), moving Alibaba to the #2 lab overall. It achieved major gains in Text Rendering (#3, +167) and Product/Branding (#4, +137). On Artificial Analysis, the model launched at #5 in Image Editing (up from #31 for the previous version) and #8 in Text to Image.

*   **Pricing:** $0.008 per input image (1K and 2K) and $0.012 (1K) or $0.024 (2K) per output image.
*   **Availability:** Live on QwenCloud and fal.

## 🔊 Alibaba TTS Model

Alibaba’s latest TTS model took #1 in English on both Artificial Analysis and Arena. Analysts ranked it as the #1 TTS model in the world, above Mistral Voxtral, Fish Audio, and ElevenLabs v4. The model was not released with open weights by default.

## 🚀 Moonshot: Kimi K3.2 Flash

Moonshot’s 335B-parameter open-weight Kimi K3.2 Flash launched day-zero on Modal’s Model APIs, currently its sole host outside Moonshot. Modal reports that K3.2 Flash beats Claude Opus 5.5 on Mercor’s APEX-Agents benchmark and outperforms K3.1 Pro at one-third the cost per task. In a production CI code-review comparison at Cherry, Kimi on Modal vs. Sonnet 5.6 scored 60.6 vs. 67.9 on Terminal-Bench, delivering ~250 vs. ~168 tok/s at $0.036 vs. $0.25 per review. Moonshot also released an early-access Life Science Plugin bundling 20 scientific skills and 10+ databases.

## ⚖️ Anthropic Controversies

Anthropic reportedly ended broad Zero Data Retention (ZDR) guarantees on Opus 5.6, returning HTTP 400 errors on direct API accounts and 403 blocks on Google Cloud unless customers accept 30-day logging (extending up to 2 years for safety-flagged prompts). This change blocked Palantir’s platform and startups with no-storage contracts. Developer @VictorTaelin stated that Anthropic refused to refund $100,000 prepaid for Claude after banning AI-research prompts. Evaluators reported aggressive classifier triggers, including cryptanalysis blocks and bio-safety triggers. Additionally, following the removal of "Umber Finch," developers documented new fingerprinting systems, including Sift (transmitting 77–78 parameters to s-cdn.anthropic.com) and an in-house collector codenamed Glistening Summit.

![figure](https://latent.space/media/wiki/654f1adef3acf9b79f9fdd0f6c6920d7f4d0620d560af8b771b732988f4ba4d6.webp)

![figure](https://latent.space/media/wiki/2c58a41c892b196034e2e80ea3ca4b964eaeb944ca4e13d2f15d827d642b2260.webp)

![figure](https://latent.space/media/wiki/4e4ae28e34a137be2b28d611128a7e1d6b4af73ced7596db9168aaef275c5626.webp)

#Alibaba #Qwen-Image-3.5 #Moonshot #Kimi #Anthropic #AI

---

*Source: [Alibaba ships the #3 Image model (and the #1 TTS model): Qwen Image 3.5 and Qwen Audio 4... but no longer open — Latent Space](https://latent.space/p/ainews-alibaba-ships-the-3-image-model-and-the-1-tts-model-qwen-image-3-5-and-qwen-audio-4-but-no-lo/)*
