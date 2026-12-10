---
title: "Tether AI Research Releases TranscribePsy2 Open Speech Recognition Family"
slug: "tether-ai-research-releases-transcribepsy2-open-speech-recognition-family"
description: "Today, Tether AI Research is releasing TranscribePsy2, the second generation of our open speech recognition family. This update brings two model variants designed for high accuracy and flexible..."
date: 2026-12-10T18:17:30+05:30
tags: [SpeechRecognition, OpenSource, AI, TetherAI]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Open Source"]
image: "https://cdn-uploads.huggingface.co/production/uploads/6468b319b2321e47d3267049/UlkIoHF8utiV_2uPcieKD.gif"
author: "Shoubhik Banerjee"
draft: false
---

# Tether AI Research Releases TranscribePsy2 Open Speech Recognition Family

Today, Tether AI Research is releasing TranscribePsy2, the second generation of our open speech recognition family. This update brings two model variants designed for high accuracy and flexible deployment across hardware platforms.

## ⚙️ Key details
- TranscribePsy2-0.6B is a 627M parameter model covering 25 European languages: Bulgarian, Croatian, Czech, Danish, Dutch, English, Estonian, Finnish, French, German, Greek, Hungarian, Italian, Latvian, Lithuanian, Maltese, Polish, Portuguese, Romanian, Russian, Slovak, Slovenian, Spanish, Swedish and Ukrainian.
- TranscribePsy2-250M-EU-sub is a 254M parameter model covering eight languages: Dutch, English, French, German, Italian, Polish, Portuguese and Spanish.
- TranscribePsy2-0.6B is fine-tuned from NVIDIA Parakeet-TDT-0.6B-v3, using training data relabelled with NVIDIA-Nemotron-3.5-Transcribe-30B-A4B and TheStageAI thewhisper-large-v3-turbo, while keeping human transcriptions where available.
- TranscribePsy2-250M-EU-sub starts from the first generation, TranscribePsy-250M-EU-sub, and is distilled from TranscribePsy2-0.6B.
- TranscribePsy2-0.6B transcribes verbatim by default and includes an optional clean mode for edited transcripts, building on the clean-mode module of Fluid Speech Pro by FluidVoice.
- Leaderboard comparisons were prepared and internally reviewed against the Open ASR Leaderboard as of 2 December 2026.

## 🚀 Availability
- Both models run on phones, laptops and workstations as GGUF (0.6B, 250M-EU-sub) with qvac-fabric-speech.cpp.
- Both models run on GPUs in PyTorch or TensorRT through fast-gpu-asr.
- Open weights are released as PyTorch (NeMo) checkpoints, a sample TensorRT build and GGUF builds from 16-bit to 4-bit under Apache 2.0.

#SpeechRecognition #OpenSource #AI #TetherAI

---

*Source: [QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone to GPU](https://huggingface.co/blog/qvac/transcribepsy2)*
*Source: [Easy to Reconstruct, Hard to Generate: Measuring the Writability of Speech Generation Targets](https://arxiv.org/abs/2612.14317v1)*
*Source: [CTC-Based Token-to-Frame Knowledge Distillation for End-to-End Speech Translation](https://arxiv.org/abs/2612.14442v1)*
