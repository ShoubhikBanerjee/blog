---
title: "Amazon Transcribe adds synchronous API for instant transcription of recorded audio"
slug: "amazon-transcribe-adds-synchronous-api-for-instant-transcription-of-recorded-audio"
description: "Amazon Transcribe announced a new synchronous API, **TranscribeAudio**, on November 20, 2026. The API lets you send a complete audio file (up to one hour) in a single request and receive the full..."
date: 2026-12-09T18:13:32+05:30
tags: [AmazonTranscribe, SpeechRecognition, SyncAPI]
categories: ["AI", "Cloud Computing", "Speech Recognition", "Artificial Intelligence"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/20/ML-22387-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon Transcribe adds synchronous API for instant transcription of recorded audio

Amazon Transcribe announced a new synchronous API, **TranscribeAudio**, on November 20, 2026. The API lets you send a complete audio file (up to one hour) in a single request and receive the full transcript within seconds, filling the gap between the existing batch and streaming modes.

## 🔍 Overview
- Prior to November 20 2026 the service offered two modes: **Batch** (upload to S3, start a job, poll for completion) and **Streaming** (persistent connection for live audio). 
- The synchronous API adds a third mode that requires no job start, no status polling, and no open connection.

## 🧩 How it works
- You provide the complete audio file (0.5 seconds – 1 hour) either inline (≤ 25 MB) or via an S3 URI (≤ 500 MB). 
- The service processes the file with the same engine used for batch transcription and returns a single response containing the transcript and all selected features.

## ⚙️ Key details
- **Audio length:** 0.5 s – 1 h
- **Maximum input size:** 25 MB inline, 500 MB from S3
- **Supported languages (11):** English, Spanish, French, Italian, German, Japanese, Portuguese, Korean, Chinese (Simplified, Traditional, Hong Kong)
- **Features included:**
  - Full transcript with word‑level timestamps
  - Smart formatting (always on)
  - Language selection or automatic identification (response includes locale, e.g., `en‑US`)
  - Speaker diarization (2–30 speakers in single‑channel audio)
  - Channel identification (up to 2 channels, e.g., agent vs. customer)
  - Custom vocabulary (inline list or reference to a pre‑created vocabulary)
  - PII redaction for English, Spanish, French, Italian, German, Portuguese (redacted transcript returned in `RedactedResults`)

## 📊 When to use each mode
| Mode | Audio length | Typical use case | Turnaround |
|------|--------------|------------------|------------|
| **Synchronous** (new) | Up to 1 hour | Voicemail, recorded support call, video clip, voice note that needs an immediate transcript while the user is waiting | Seconds |
| **Batch** | > 1 hour or bulk files | Large‑scale archives, nightly processing | Longer (polling or notification) |
| **Streaming** | Live capture | Push‑to‑talk, barge‑in, full‑duplex conversations where partial results are needed while the speaker is still talking | Real‑time |

## 🚀 Availability
- The synchronous API is available immediately after the November 20 2026 launch and uses the same pricing and authentication model as existing Amazon Transcribe services.

## 💡 Why it matters
- Many voice‑driven applications work with audio that is already recorded but still need the transcript instantly (e.g., voice notes, turn‑based assistants). The synchronous API eliminates the wait associated with batch jobs while avoiding the complexity of a streaming connection.
- Developers can now choose the most appropriate mode—batch, streaming, or synchronous—based on file size and latency requirements, using a single service with a consistent feature set.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/20/ML-22387-1.jpg)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/20/ML-22387-3.jpg)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/20/ML-22387-4.jpg)

#AmazonTranscribe #SpeechRecognition #SyncAPI

---

*Source: [Get transcripts in seconds with the new Amazon Transcribe synchronous API | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/get-transcripts-in-seconds-with-the-new-amazon-transcribe-synchronous-api/)*
