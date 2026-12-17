---
title: "New tool combines Gemini, Veo, and ffmpeg for AI video generation"
slug: "new-tool-combines-gemini-veo-and-ffmpeg-for-ai-video-generation"
description: "A new AI-assisted storyboard and video generation tool has been identified. It integrates Gemini for text and frame generation, Vertex AI Veo for transition clips, and ffmpeg for final video assembly."
date: 2026-12-17T22:13:15+05:30
tags: [Gemini, VideoGeneration, Storyboard, AIWorkflow, Veo]
categories: ["AI", "Generative AI", "Video Production", "AI Tools", "Multimedia"]
image: "https://avatars.githubusercontent.com/u/151105947?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New tool combines Gemini, Veo, and ffmpeg for AI video generation

A new AI-assisted storyboard and video generation tool has been identified. It integrates Gemini for text and frame generation, Vertex AI Veo for transition clips, and ffmpeg for final video assembly.

## 🔍 Overview

The tool allows users to create and edit storyboards, preview stills, render individual shots, and assemble MP4 files. It supports optional narration and music. Users can open example projects, including a 20-second four-shot lighthouse story or a landscape sequence with 2–12 shots. Both example projects work without API keys. Users can also write a script or generate a structured shot list; invalid lists receive one repair attempt. Missing images must be replaced or regenerated before rendering.

## 🧩 How it works

- **Generation**: Uses Gemini for storyboard text and frames, Vertex AI Veo for transition clips, and ffmpeg for stitching the final video.
- **References**: Accepts up to four references for Gemini, Grok, and MiniMax H3-Image, or one character for image-01.
- **Editing**: Users can edit prompts, replace images, compare the previous image, and lock shot settings. Locks preserve stills, though changing an adjacent frame can still invalidate an interpolated clip.
- **Interpolation**: Options include first/last-frame interpolation, a standalone shot, a local still hold, or MiniMax H3 reference generation.
- **Preview**: Timing can be previewed locally.
- **Cost Estimation**: An optional estimate uses selected MiniMax output rates from 2026-12-16.

## ⚙️ Key details

- **Rendering**: Users can render one clip or assemble the entire film. The board is saved before submission.
- **Resumption**: After an interruption, users can load the same gallery item to resume. Completed clips are reused, and recorded operation IDs are polled before resubmitting. Duplicate work is coalesced within one backend process. If a connection drops before a task ID is received, the provider dashboard should be checked.
- **Logs and Cache**: Built-in logs and gallery management are included. Clearing logs does not clear the cache.
- **Review**: Users can optionally submit a compressed clip, its opening reference, and motion description to Gemini for a timestamped review. This may incur fees.
- **Audio Mixing**: Voice and music can be mixed on the assembled file using MP3 or WAV tracks up to 32 MiB each, both starting at zero. A separate mix can be saved.
- **Export**: A portable v2 JSON includes current stills, references, and script up to 128 MiB. Audio, videos, alternate stills, and task history must be kept separately. The `继续编辑` function reopens the recent project, and projects can be searched by title in `项目库`.

| Component | Role |
| :--- | :--- |
| Gemini | Generates storyboard text and frames |
| Vertex AI Veo | Generates transition clips |
| ffmpeg | Stitches the final video |

#Gemini #VideoGeneration #Storyboard #AIWorkflow #Veo

---

*Source: [0xsline/StoryGen-Atelier](https://github.com/0xsline/StoryGen-Atelier)*
