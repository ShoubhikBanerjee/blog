---
title: "Arabic Instructions Improve NVIDIA Nemotron 3.5 Transcribe WER"
slug: "arabic-instructions-improve-nvidia-nemotron-3-5-transcribe-wer"
description: "NVIDIA Nemotron 3.5 Transcribe, an instruction-following speech model, demonstrated significantly lower word error rates (WER) when prompted with Arabic instructions compared to English instructions..."
date: 2026-12-18T22:09:11+05:30
tags: [NVIDIA, SpeechRecognition, ArabicNLP, MachineLearning]
categories: ["AI", "Machine Learning", "Natural Language Processing", "Speech Recognition"]
image: "https://cdn-uploads.huggingface.co/production/uploads/69d3b8f1ff3dcb003329920a/b7s-be0ljn8ThuMAeMc-f.jpeg"
author: "Shoubhik Banerjee"
draft: false
---

# Arabic Instructions Improve NVIDIA Nemotron 3.5 Transcribe WER

NVIDIA Nemotron 3.5 Transcribe, an instruction-following speech model, demonstrated significantly lower word error rates (WER) when prompted with Arabic instructions compared to English instructions on a specific Arabic test set. The evaluation highlighted that the language and content of the text instruction directly influence the model's output accuracy and script generation.

## 🔍 Overview

The comparison focused on the SADA test set, which contains 6,189 clips. When using the Arabic instruction, the model's WER was 19.9% lower than when using the English instruction. This translates to an absolute improvement of 11.28 percentage points in WER. A broader comparison across the six test sets of the Open Universal Arabic ASR Leaderboard also showed lower error rates with the Arabic instruction, although these runs utilized different hardware.

## 🧩 How it works

Nemotron 3.5 Transcribe combines a speech encoder that converts audio into embeddings with a language model that generates the transcript from those embeddings and the user's text instruction. The audio passes through a Parallel Expert Encoder where an ASR branch processes acoustic features and a frozen diarization branch supplies speaker activity. The text instruction can specify various output styles, including verbatim text, cleaned written form, translation, or speaker labels.

In this evaluation, the specific instructions were:
*   **Arabic instruction:** Requested a verbatim transcript in the spoken Arabic variety using Arabic letters, without translation or correction.
*   **English instruction:** Explicitly requested Arabic script, yet outputs on some clips used Tamil, Devanagari, Latin, Cyrillic, or other writing systems. In one case, the English prompt produced text in Tamil script.

## ⚙️ Key details

The matched comparison kept the audio, model weights, decoding settings, and scorer fixed, changing only the instruction. The impact of the instruction language was broken down as follows:

| Output Category | Clip Count | Contribution to WER Decrease |
| :--- | :--- | :--- |
| Switched to Arabic Script | 1,900 | 9.24 points |
| Arabic Script in Both | 3,835 | 1.82 points |
| Other Clips | 454 | ~0.22 points |

Most of the gain in WER came from clips that switched to Arabic script. Under the English prompt, predominantly non-Arabic outputs fell from 2,317 clips to 422 clips with the Arabic prompt. A clip was considered predominantly non-Arabic if fewer than half its letters used Arabic script, assuming a nonempty output with letters.

Further analysis separated the effect of instruction language from instruction content:
*   With the original English instruction content, switching the prompt language to Arabic lowered WER by 10.47 points.
*   With the other instruction content, switching from English to Arabic lowered WER by 5.90 points.
*   The 4.57-point difference between these effects indicates an interaction where the effect of prompt language depended on the wording.
*   Within the English language, the second instruction's content lowered WER by 5.38 points.
*   Within the Arabic language, the content difference was 0.81 points.

## 💡 Why it matters

Speech varies significantly across Modern Standard Arabic (MSA) and regional dialects, and reference transcripts reflect specific choices regarding spelling, disfluencies, numbers, and code-switching. Using an Arabic instruction that explicitly requests the spoken variety in Arabic script aligns better with the acoustic data, reducing the likelihood of the model producing transcripts in incorrect writing systems. The Open Universal Arabic ASR Leaderboard provides six test sets drawn from SADA, Common Voice 18.0, MASC clean and noisy, MGB-2, and Casablanca, with manifests containing 46,757 clips (roughly 60 hours of audio), providing a standardized environment for evaluating these models.

![figure](https://cdn-uploads.huggingface.co/production/uploads/69d3b8f1ff3dcb003329920a/bi3vrKCfIqpDyhHeJgnVR.png)

![figure](https://cdn-uploads.huggingface.co/production/uploads/69d3b8f1ff3dcb003329920a/rWUFflQeIjUkVJOa7gCOM.png)

#NVIDIA #SpeechRecognition #ArabicNLP #MachineLearning

---

*Source: [Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters](https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts)*
