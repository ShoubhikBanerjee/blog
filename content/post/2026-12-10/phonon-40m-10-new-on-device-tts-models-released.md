---
title: "Phonon 40M: 10 new on-device TTS models released"
slug: "phonon-40m-10-new-on-device-tts-models-released"
description: "In October, a new release of Phonon, a small text-to-speech model that runs on local devices, was made available. The update introduced five additional languages—English, French, German, Spanish, and..."
date: 2026-12-10T22:09:02+05:30
tags: [TextToSpeech, OnDeviceAI, HuggingFace, OpenSource, Phonon]
categories: ["AI", "Natural Language Processing", "Machine Learning", "Open Source AI", "Speech Synthesis"]
image: "https://huggingface.co/blog/assets/phonon-15-languages/thumbnail.png"
author: "Shoubhik Banerjee"
draft: false
---

# Phonon 40M: 10 new on-device TTS models released

In October, a new release of Phonon, a small text-to-speech model that runs on local devices, was made available. The update introduced five additional languages—English, French, German, Spanish, and Portuguese—bringing the total count to 15.

## 📊 Performance and Comparisons
Since the initial release, Phonon models have exceeded one million downloads on Hugging Face. In blind tests, native listeners preferred Phonon over the open on-device models it was compared with in every language tested. 

Specific comparisons included:
- **Naturalness and expressiveness:** Tested against the leading on-device model in each language, including Kokoro (Hindi, Italian), tiny-voca (Arabic, Hindi), Supertonic 3 (Arabic, Dutch, Finnish, Japanese, Korean, Polish, Swedish), and OmniVoice (Norwegian).
- **Intelligibility:** Evaluated against every model on the Open TTS Leaderboard.

In blind tests on expressive sentences, native listeners selected Phonon in 78% to 97% of votes in nine of the ten languages. In Norwegian, Phonon outperformed OmniVoice, a model approximately 15 times its size, winning 61% of the votes.

## 🏆 Leaderboard Rankings
The Open TTS Leaderboard now covers 35 languages, ranking models by intelligibility through word error rates. 

- Phonon ranks first in both fixed voice and voice cloning in nine out of ten languages.
- The next best models are typically 10 to 100 times larger, such as OmniVoice 0.6B, Ming-3.0 0.5B, IndexTTS-2.5 0.8B, Qwen3-TTS 1.7B, VoxCPM2 2B, and higgs-tts-3 4B.
- Phonon ranks second only in Italian with a fixed voice, where Reverb-TTS, roughly 7 times larger, leads by a small margin.

## 🧩 Technical Specifications
Each language-specific model contains about 40M parameters, allowing it to run on phones, laptops, or in a browser tab on CPU. On a single core of a MacBook Pro (Apple M5 Pro), the model generates speech 35 times faster than real time, with the first audio appearing after approximately 5 ms. 

Key capabilities include:
- Built-in voices for each language.
- Additional voices available in gradium/phonon-voices.
- Voice cloning from short recordings.
- Use of custom voices designed in Gradium Studio.
- Compatibility with Transformers from day one.

## ⚙️ Availability and Licensing
All ten new models are released under the CC BY-NC 4.0 licence, permitting free use for research and non-commercial purposes. 

For local execution, the open-source inference engine `ptts` is provided. Written in Rust, it requires no PyTorch and supports:
- **CPUs:** x86, Arm, and WebAssembly in the browser.
- **GPUs:** CUDA, Metal, Vulkan, and WebGPU.
- **NPUs.**

Users can also experience the new languages running in the browser via the Phonon Space.

#TextToSpeech #OnDeviceAI #HuggingFace #OpenSource #Phonon

---

*Source: [Phonon TTS now speaks 15 languages](https://huggingface.co/blog/phonon-15-languages)*
