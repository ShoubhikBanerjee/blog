---
title: "Open-source tool converts long videos into short AI clips"
slug: "open-source-tool-converts-long-videos-into-short-ai-clips"
description: "An open-source project offers an AI auto-clipper and teaser generator that transforms long-form videos into cinematic short clips, featuring AI-powered highlights, karaoke subtitles, and..."
date: 2026-12-03T18:10:09+05:30
tags: [AI, VideoProcessing, AutomatedContent, OpenSource, Whisper, Gemini]
categories: ["AI", "Machine Learning", "Video Processing", "Computer Vision", "Natural Language Processing"]
image: "https://avatars.githubusercontent.com/u/37763569?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Open-source tool converts long videos into short AI clips

An open-source project offers an AI auto-clipper and teaser generator that transforms long-form videos into cinematic short clips, featuring AI-powered highlights, karaoke subtitles, and auto-thumbnails. The system utilizes a combination of transcription, analysis, and media processing models to automate the content curation and publishing workflow.

## 🔍 Overview
The tool is designed to create high-retention short-form content from longer recordings. It includes features such as smart face-tracking, kinetic karaoke subtitles, contextual B-roll integration, AI voice-overs, and automated uploaders for platforms like YouTube and Facebook.

## 🧩 How It Works
The pipeline integrates several specialized AI models to handle transcription, analysis, and visual processing:

| Component | Technology / Model | Function |
| :--- | :--- | :--- |
| Transcription | Faster-Whisper (large-v3) | Word-level transcription of video audio. |
| Content Curation | Google Gemini, NVIDIA NIM, vLLM, or LiteLLM | Analyzes transcripts, selects highlights, and generates metadata. |
| Face Tracking | MediaPipe BlazeFace (Short-Range) | Smart auto-framing with smooth pan, deadzone, and anti-jitter algorithms. |
| Speaker Diarization | Pyannote | Auto speaker diarization for podcast split-screen layouts. |
| Voice-Over | Gemini and edge-tts | Generates scripts and free text-to-speech audio for commentary videos. |

## ⚙️ Key Details
The system includes specific visual and audio processing features to enhance clip quality:

*   **Cinematic Elements:** Includes a 3-second hook with dark overlay, cinematic bars, and TV Glitch transitions, as well as a keyword B-roll integration that auto-fetches contextual stock footage from Pexels.
*   **Typography:** Features word-by-word highlighted `.ASS` subtitles in an Alex Hormozi or Veed style, along with AI-driven kinetic typography using bounce/stagger animations and a dual-font system.
*   **Audio Engineering:** Supports local BGM asset pools with sidechain ducking (auto-lowering during speech) or constant low-volume background modes, with auto-looping for MP3 files.
*   **Podcast Features:** Offers top-bottom split-screen layouts for 9:16 formats, supporting three or more speakers across multiple scenes with per-speaker frozen frame fallback and camera switching based on active speaker detection.
*   **Metadata & Watermarks:** Generates English metadata for YouTube and TikTok and includes a watermark engine with adjustable position, padding, opacity, and auto-scaling.

## 🚀 Availability
The project supports automated distribution and deployment options:

*   **Auto-Uploaders:** Optional integration for YouTube (with scheduling) and Facebook Reels (via Meta Graph API with smart scheduling that publishes the first clip immediately and schedules subsequent ones).
*   **Deployment:** An experimental Kaggle vLLM setup is available, including a notebook and guide for preparing an isolated server for a supported single 16 GB GPU. A T4 log confirms one successful short-transcript evaluation in this environment.

#AI #VideoProcessing #AutomatedContent #OpenSource #Whisper #Gemini

---

*Source: [NaufalRizqullah/opensource-clipping](https://github.com/NaufalRizqullah/opensource-clipping)*
