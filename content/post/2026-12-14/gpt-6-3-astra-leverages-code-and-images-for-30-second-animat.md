---
title: "GPT-6.3 Astra leverages code and images for 30-second animations"
slug: "gpt-6-3-astra-leverages-code-and-images-for-30-second-animations"
description: "OpenAI’s GPT-6.3 Astra, which has been generally available for about 48 hours, is gaining attention for its capabilities in 2D and 3D animation and modeling. The model has demonstrated an ability to..."
date: 2026-12-14T06:10:39+05:30
tags: [OpenAI, GPT63, AIAnimation, GenerativeAI, Coding]
categories: ["AI", "Machine Learning", "Generative AI", "Software Development", "Computer Graphics"]
image: "https://static.simonwillison.net/static/2026/triptych.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# GPT-6.3 Astra leverages code and images for 30-second animations

OpenAI’s GPT-6.3 Astra, which has been generally available for about 48 hours, is gaining attention for its capabilities in 2D and 3D animation and modeling. The model has demonstrated an ability to generate short-form video content by combining image generation with custom code execution.

## 🧩 How it works

Astra achieves animation results by writing code rather than relying solely on a dedicated video generation model. In one documented instance, the model used the `image_gen` tool to create several reference images before writing a custom animation engine in C++ to produce a 30-second video. The specific implementation included:

- 1,635 lines of C++
- 660 lines of Python
- 158 lines of JavaScript

The generated video is composed of six images, each structured as a triptych consisting of three panels. Specific code modules handle different visual effects, such as `tears.h` for fluid simulation and `cycling.h` for deforming image parts to simulate movement.

| Component | Function |
| :--- | :--- |
| `tears.h` | Fluid simulation engine for tears |
| `money.h` | Generates rotating coins and fluttering bank notes in code |
| `cycling.h` | Extracts and deforms leg parts of an image to simulate cycling |
| `speech.py` | Audio narration using CMU’s Flite speech synthesis engine via Python ctypes |
| `type.js` | Captions rendered using Node, OpenSans-ExtraBold.ttf, and NotoColorEmoji.ttf |

The musical score was composed using Python, utilizing FluidSynth and the TimGM6mb.sf2 sound font to provide instruments.

## ⚙️ Key details

Users have observed that GPT-6.3 Astra often defaults to "Ultra" mode, which provides a higher usage allowance compared to previous versions. One user on the $200/month OpenAI plan noted that the 3x usage allowance for GPT-6.3 compared to GPT-6.2 allows for frequent use of Ultra mode within budget constraints. The model has also been observed integrating personal context from the ChatGPT memory feature into conversations without explicit prompting, including references to specific user benchmarks like "pelicans on bicycles."

## 🚀 Availability

GPT-6.3 Astra is available through the ChatGPT iOS app and ChatGPT Work sessions. OpenAI previously retired their video generation model, Sora, earlier this year, leaving static image generation and code execution as the primary tools for creating dynamic media with Astra.

#OpenAI #GPT-6.3 #AIAnimation #GenerativeAI #Coding

---

*Source: [GPT-6.3 Astra is a beast at video creation and 3D modeling](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/)*
