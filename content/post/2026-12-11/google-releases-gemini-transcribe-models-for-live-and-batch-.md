---
title: "Google releases Gemini Transcribe models for live and batch speech recognition"
slug: "google-releases-gemini-transcribe-models-for-live-and-batch-speech-recognition"
description: "Today we are announcing Gemini Transcribe Live 1 and Gemini Transcribe 1, building on our previously released transcription models. Both models deliver higher accuracy and let you add up to 1,000..."
date: 2026-12-11T22:18:39+05:30
tags: [Gemini, Transcription, SpeechRecognition, GoogleAI, VoiceAgents]
categories: ["AI", "Natural Language Processing", "Audio AI", "Machine Learning", "Enterprise Software"]
image: "https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini_transcribe_bundle__blog-header.width-1300.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Google releases Gemini Transcribe models for live and batch speech recognition

Today we are announcing Gemini Transcribe Live 1 and Gemini Transcribe 1, building on our previously released transcription models. Both models deliver higher accuracy and let you add up to 1,000 custom terms to improve recognition, tailored for two core transcription workflows.

## 🧩 Model capabilities

- **Gemini Transcribe Live 1**: Built for real-time streaming cascaded voice agents and live phone calls (8kHz telephony), with stronger recognition for short, noisy spoken replies and alphanumerics.
- **Gemini Transcribe 1**: Built for batch transcription on audio up to 8 hours long, offering word-level timestamps and recognition of up to 8 speakers on recordings under 15 minutes.

Both models automatically identify and return the language tags of the spoken audio, allowing downstream applications to skip manual language selection, automatically route calls, pick regional formatting, and trigger regional compliance workflows.

| Model | Primary Use Case | Key Features |
| :--- | :--- | :--- |
| Gemini Transcribe Live 1 | Real-time streaming & telephony | 88 languages; handles rapid voice-agent turn-taking; captures alphanumeric codes |
| Gemini Transcribe 1 | Batch transcription (up to 8 hours) | 93 languages; word-level timestamps; separates up to 8 speakers (under 15 min) |

## 📊 Performance benchmarks

On Voice Arena, Gemini Transcribe Live 1 ranks #1 for streaming on both word error rate (WER) and entity accuracy, staying accurate even through background chatter, and #3 for pre-recorded audio. On Artificial Analysis, Gemini Transcribe Live 1 reaches a 2.6% streaming WER (#3 overall) and Gemini Transcribe 1 achieves 2.2% on non-streaming WER, down from 2.6%. On FLEURS, both models deliver consistently low word error rates across 25 major languages, with 19 below 5% WER/CER. Gemini Transcribe 1 processes pre-recorded audio ~30% faster than Gemini 3.5 Transcribe.

## ⚙️ Customization and integration

With custom vocabulary biasing, teams can pass up to 1,000 domain-specific terms in a single request, ensuring both Gemini Transcribe Live 1 and Gemini Transcribe 1 spell them correctly when spoken and leave them out when they are not. Gemini Transcribe 1 and Gemini Transcribe Live 1 fit directly into existing production stacks on Google AI Studio and Gemini for business. Real-time voice platforms like Pipecat, Agora, LiveKit, and Stream are already integrating Gemini Transcribe Live 1, enabling teams to drop streaming transcription directly into voice agents, telephony pipelines, and web apps.

## 🚀 Availability

- **For Developers**: Available today via the Gemini API and Google AI Studio.
- **For Enterprises**: Generally available in Gemini for business via API and the console.

![figure](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini_transcribe_bundle__blog-he.width-200.format-webp.webp)

![figure](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-transcribe__benchmark__Vo.height-605.format-webp.webp)

![figure](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-transcribe__benchmark__FL.height-605.format-webp.webp)

#Gemini #Transcription #SpeechRecognition #GoogleAI #VoiceAgents

---

*Source: [Accurate, robust transcription for real-world audio](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)*
