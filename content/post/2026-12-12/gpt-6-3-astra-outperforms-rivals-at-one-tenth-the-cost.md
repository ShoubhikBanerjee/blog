---
title: "GPT-6.3 Astra outperforms rivals at one-tenth the cost"
slug: "gpt-6-3-astra-outperforms-rivals-at-one-tenth-the-cost"
description: "OpenAI has rolled out GPT-6.3 Astra, a frontier model that scores higher than Gemini 4 Neon and Claude Fable 5.2 on Terminal-Bench 4.1 while operating at one-tenth of Fable’s cost per task. The..."
date: 2026-12-12T12:07:58+05:30
tags: [OpenAI, GPT63, API, Multimodal, AIAgents]
categories: ["AI", "Artificial Intelligence", "Model Evaluation", "API Development", "Multimodal Learning"]
author: "Shoubhik Banerjee"
draft: false
---

# GPT-6.3 Astra outperforms rivals at one-tenth the cost

OpenAI has rolled out GPT-6.3 Astra, a frontier model that scores higher than Gemini 4 Neon and Claude Fable 5.2 on Terminal-Bench 4.1 while operating at one-tenth of Fable’s cost per task. The update also introduces faster serving speeds, expanded multimodal capabilities, and a new persistent reasoning mode available via the Responses API.

## 📊 Performance and cost
GPT-6.3 Astra delivers a 2-point gain over GPT-6.2 Astra, costing only ~4k extra output tokens per task. In comparison, Claude Fable 5.2 spends ~230k more output tokens per task than GPT-6.3 Astra for its 1-point lead. Artificial Analysis still rates Fable 5.2 Max a point ahead of GPT 6. Astra Max, but notes the significant cost difference.

## 🚀 Availability and speed
OpenAI is increasing GPT-6.3 Astra usage by 3x compared to GPT-6.2 Astra for ChatGPT Plus, Pro, and Business users. In the API, serving speeds for both standard and fast modes are increased by 25%, making GPT-6.3 Astra the fastest frontier model to date.

## 🧩 Multimodal features
The Responses API now supports direct audio input and a video understanding tool to inspect recordings. Video understanding is tool-based, requiring users to either upload the video to OpenAI first or implement client-side execution of the new `video_read_call` tool. This tool requests frames at 2fps, 768x432 resolution from 1-3s intervals, expecting the return of four base64-encoded frame images plus encoded audio/wav data.

## ⚙️ Persistent reasoning
A new persistent reasoning mode allows the model to work toward a goal across multiple tool calls. Developers can send specific JSON to the Responses API to give the model up to 24 hours to reach a conclusion:

```json
reasoning={"experimental": {"persistent": {"deadline": "24h"}}}
```

#OpenAI #GPT-6.3 #API #Multimodal #AIAgents

---

*Source: [GPT-6.3 Astra](https://simonwillison.net/2026/Dec/11/gpt-63-astra/)*
