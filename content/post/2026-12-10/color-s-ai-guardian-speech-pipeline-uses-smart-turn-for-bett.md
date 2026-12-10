---
title: "Color's AI Guardian Speech Pipeline Uses Smart Turn for Better Endpointing"
slug: "color-s-ai-guardian-speech-pipeline-uses-smart-turn-for-better-endpointing"
description: "Color is an AI agent designed to function as a personal guardian, remembering important details and handling tasks like booking reservations before the user explicitly asks. It features a distinct..."
date: 2026-12-10T22:09:02+05:30
tags: [AIAgents, SpeechAI, HuggingFace, RealtimeAudio, TTS]
categories: ["AI", "Natural Language Processing", "Audio & Speech Technology", "AI Agents", "Model Optimization"]
image: "https://huggingface.co/blog/assets/color-speech/thumbnail.png"
author: "Shoubhik Banerjee"
draft: false
---

# Color's AI Guardian Speech Pipeline Uses Smart Turn for Better Endpointing

Color is an AI agent designed to function as a personal guardian, remembering important details and handling tasks like booking reservations before the user explicitly asks. It features a distinct personality and voice, aiming to provide a caring experience that feels distinct from other AI agents. The system uses Hugging Face's speech-to-speech framework for its design, allowing for the swapping of components like endpointing models and inference engines to optimize the user experience.

## 🧩 How it works
The core challenge for Color’s speech pipeline was distinguishing between natural pauses in conversation and the actual end of a user's turn. For example, if a user says "Yes, dinner sounds great…" followed by "Can you check when my sister gets in?", an earlier system might have treated the first pause as a complete turn, missing the follow-up request.

Previously, the system relied on Silero VAD to detect silence and a LiveKit MultiLingual endpointing model to read transcripts and decide when a turn ended. This approach could not differentiate between assertive statements (where the turn is done) and hesitant ones (where more speech is coming), leading to frequent spurious end-of-turn events.

The new design retains Silero gate periods for short silences but introduces Pipecat’s Smart Turn v3.2 model. This model analyzes user audio to understand not just the content but also the acoustic characteristics of the speech. It operates alongside Qwen3-ASR, which handles the final transcription of the speech.

## ⚙️ Key details
The shift to the Smart Turn model resulted in significant performance improvements across several metrics due to its lightweight nature and acoustic endpointing capabilities:

| Metric | Previous System | New System | Change |
| :--- | :--- | :--- | :--- |
| Model Size | LiveKit Multilingual | 8.68 MB ONNX checkpoint | 98% smaller |
| Wait Time | N/A | N/A | 61% less waiting for detector |
| Premature Turn Processing | N/A | N/A | 25% lower rate |
| Startup Time | 1.63 seconds | 178 milliseconds | 89% reduction |
| CPU Usage (1 min audio) | 6.33 CPU-seconds | 3.45 seconds | 45% reduction |

Regarding the text-to-speech (TTS) output, the team initially used a patched version of the vLLM-Omni inference engine to serve a custom Qwen3-TTS checkpoint. This custom build preserved voice continuity across turns, avoiding jarring tone jumps common in AI speech systems, but it required maintaining a private fork and custom images that lagged behind upstream releases.

To simplify maintenance, the team switched to the HF S2S Qwen speech client, which is compatible with standard vLLM-Omni. Instead of building multi-gigabyte custom images, they packaged Color’s voice speaker embedding and reference audio codes into an 11 KB speaker profile. This allows the team to use stock vLLM-Omni images, upgrade easily to the latest versions, and stream audio with decoder context preserved across chunks and sessions. While most TTS systems do not pair generated audio with phonetic information, Color’s approach ensures that the voice characteristics travel with the model data.

## 💡 Why it matters
By replacing heavy transcript-based endpointing with a lightweight acoustic model, Color achieves a faster, more responsive real-time pipeline. This reduces interruptions caused by premature turn processing and lowers computational resource usage, enabling a smoother conversational experience that adheres to the product's direction of providing a caring, proactive AI guardian.

![figure](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/color-speech/color-banner.webp)

![figure](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/color-speech/speech-path.webp)

#AIAgents #SpeechAI #HuggingFace #Real-timeAudio #TTS

---

*Source: [Accelerating Color’s beta development with open models](https://huggingface.co/blog/color-speech)*
