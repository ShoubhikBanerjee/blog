---
title: "BosonAI Benchmarks Voice Cloning in 110 Languages"
slug: "bosonai-benchmarks-voice-cloning-in-110-languages"
description: "BosonAI has released Higgs-Multilingual, an open-source text-to-speech benchmark designed to assess voice cloning capabilities across 110 languages using reference recordings from over 8,000 speakers."
date: 2026-12-07T22:12:04+05:30
tags: [VoiceCloning, BosonAI, HiggsMultilingual, TextToSpeech, AIBenchmark]
categories: ["AI", "Speech Recognition", "AI Safety", "Natural Language Processing", "Open Source AI"]
image: "https://substackcdn.com/image/fetch/$s_!3yYS!,w_1200,h_675,c_fill,f_jpg,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd6d17996-2bef-40a4-abe3-be72a0e8a227_258x258.png"
author: "Shoubhik Banerjee"
draft: false
---

# BosonAI Benchmarks Voice Cloning in 110 Languages

BosonAI has released Higgs-Multilingual, an open-source text-to-speech benchmark designed to assess voice cloning capabilities across 110 languages using reference recordings from over 8,000 speakers.

## 🔍 Overview

Higgs-Multilingual evaluates how well AI systems can clone voices by providing each system with a short recording of a speaker and requiring it to generate a new sentence in that speaker’s voice. The benchmark is noted for covering the largest set of languages and having a healthy amount of recorded data.

## ⚙️ Key details

Results are evaluated based on two metrics: word error rate (accuracy) and speaker similarity (cloning quality). The findings reveal a significant divergence between these two categories:

- **Accuracy Rankings:** The ranking for word error rate is largely determined by language coverage. The top three models, which support nearly all 110 languages, are:
  - Higgs TTS 3.1 (7.9% word error rate)
  - OmniVoice (9.3% word error rate)
  - Higgs TTS 3 (10.5% word error rate)
- **Regional Performance:** All models perform worse on lower-resource languages. Africa, which contains most of the benchmark’s lowest-resource languages, is one of the two hardest regions for every model.
- **Cloning Rankings:** Voice cloning results differ significantly from accuracy results. OmniVoice and VoxCPM2 produced the most similar voices to reference speakers, yet VoxCPM2 ranked ninth on accuracy.

## 💡 Why it matters

Benchmarks like Higgs-Multilingual provide insight into the widely available voice spoofing capabilities of modern AI systems. While commercially valuable, these results indicate how easily AI can mimic a person’s voice with relatively few recordings, raising significant concerns about the potential for criminal misuse.

![figure](https://substackcdn.com/image/fetch/$s_!X6SM!,e_trim:10:white/e_trim:10:transparent/h_72,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9b933b21-aef3-4abf-8aa2-c6b2b6dcd17e_1316x448.png)

#VoiceCloning #BosonAI #Higgs-Multilingual #TextToSpeech #AIBenchmark

---

*Source: [Import AI 484: Semi-autonomous AI research; Google's cell LLM; and a love letter for an AI](https://importai.substack.com/p/import-ai-484-semi-autonomous-ai)*
