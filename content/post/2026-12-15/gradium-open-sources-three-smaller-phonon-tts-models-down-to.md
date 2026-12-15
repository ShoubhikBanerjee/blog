---
title: "Gradium Open-Sources Three Smaller Phonon TTS Models Down to 11.5 MB"
slug: "gradium-open-sources-three-smaller-phonon-tts-models-down-to-11-5-mb"
description: "Gradium has released three new, much smaller English text-to-speech models built on the open-source Phonon architecture first shipped on October 20. The smallest model downloads at just 11.5 MB and..."
date: 2026-12-15T22:12:05+05:30
tags: [texttospeech, opensourceAI, ondeviceinference, Gradium, voicecloning]
categories: ["AI", "Natural Language Processing", "Speech Synthesis", "Open Source AI", "Edge Computing"]
image: "https://huggingface.co/blog/assets/phonon-small/thumbnail.png"
author: "Shoubhik Banerjee"
draft: false
---

# Gradium Open-Sources Three Smaller Phonon TTS Models Down to 11.5 MB

Gradium has released three new, much smaller English text-to-speech models built on the open-source Phonon architecture first shipped on October 20. The smallest model downloads at just 11.5 MB and more than 5x smaller than the original, all running with no server and no network.

## 📦 Overview

The October 20 release of Gradium Phonon introduced open-source text-to-speech that runs locally with no server and no network. Today's update adds three smaller English models, reducing the minimum download to 11.5 MB. All three are open-weight and available on the Hugging Face Hub.

## 🧩 Model Variants

| Model | Voices | Download (q8) | Download (full precision) |
|---|---|---|---|
| Phonon 4.5M | 9 built-in voices, embedded in the weights | 11.5 MB | 21.9 MB |
| Phonon 6.8M | Built-in, or any voice designed/cloned in Gradium Studio | 14.6 MB | 26.2 MB |
| Phonon 13M | Built-in, or any voice designed/cloned in Gradium Studio | 22.1 MB | 39.3 MB |

Model names count only the main network. The codec shrank from 10.3 M parameters in the October release to 2.7 M today—almost 4x smaller—and all three models share that 2.7 M decoder. The full Phonon 4.5M is 7.2 M parameters including the codec.

## ⚙️ Key Details

- Custom voices can be designed from a text description or cloned from a short recording in Gradium Studio, then downloaded for use with any of the 6.8 M and 13 M models.
- No other model this small offers that level of voice-choice flexibility (as far as Gradium knows).
- Phonon 13 M posts a 1.83% word error rate on the hard-sentences benchmark, compared with 2.08% for the October Phonon 31 M.
- The hard-sentences set (numbers, dates, currencies, abbreviations, names) is published on Hugging Face as `gradium/tts-hard-sentences-202610`.
- LLM-judged word error rate is used; lower is better.

## 🏆 Performance & Testing

In a blind pairwise listening test (December 2026, 2,851 total votes, 60–160 per pair, 20 English sentences) comparing the three new models against Phonon 31 M, Kokoro (82 M), and Magpie (357 M), listeners preferred Phonon 13 M over the 31 M model in 89 of 152 head-to-head comparisons (Elo 1563 vs 1512).

RTF (real-time factor; higher means faster than real-time) was measured across several platforms:

| Platform | Phonon 4.5 M | Phonon 6.8 M | Phonon 13 M |
|---|---|---|---|
| Mac M5 Pro, CPU 1 core + KleidiAI | 93.5x / 1 ms | 88.5x / 1 ms | 82.0x / 2 ms |
| Mac M5 Pro, WebGPU | 288x / 2 ms | 267x / 2 ms | 238x / 2 ms |
| iPhone 16 Pro, Core ML (ANE) | 86.2x / 4 ms | 81.5x / 4 ms | 77.3x / 6 ms |
| L4, CUDA | 127x / 4 ms | 120x / 4 ms | 114x / 4 ms |
| VENTUNO Q, NPU | 35.6x / 6 ms | 34.8x / 6 ms | 30.5x / 7 ms |
| Pi 5, CPU 1 core | 9.6x / 12 ms | 9.2x / 16 ms | 8.5x / 24 ms |

On the Hugging Face Open TTS Leaderboard, the new models rank among the top 10, particularly with voice cloning.

## 💡 Why It Matters

At under 12 MB, the smallest model fits on virtually any device and runs entirely offline. The ability to select or generate a custom voice at this size—paired with sub-2 ms latency on modern Macs—opens up on-device, personalized speech for applications that previously required a cloud connection or a much larger model.

## 🚀 Availability

All three models are open-weight on the Hugging Face Hub. Custom voice design and cloning are available through Gradium Studio, with the resulting voices downloadable for use with Phonon 6.8 M and 13 M.

![figure](https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/hero_elo_vs_size.png)

![figure](https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/elo_chart.png)

![figure](https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/accuracy_chart.png)

#text-to-speech #open-source-AI #on-device-inference #Gradium #voice-cloning

---

*Source: [Phonon gets smaller: open-sourcing three Text-to-Speech models from 12 MB to 22 MB](https://huggingface.co/blog/phonon-small)*
