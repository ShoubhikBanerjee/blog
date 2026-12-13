---
title: "New Fast Native Go Audio Visualization Tool Released"
slug: "new-fast-native-go-audio-visualization-tool-released"
description: "A new tool built by @steipete provides fast audio visualization using native Go with no Python dependencies, including a bundled `ffmpeg` to support batch and server runs without host audio tooling."
date: 2026-12-13T18:07:54+05:30
tags: [Go, Audio, Visualization, FFmpeg]
categories: ["AI", "Software Development", "Audio Processing", "Tools"]
image: "https://avatars.githubusercontent.com/u/252820863?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New Fast Native Go Audio Visualization Tool Released

A new tool built by @steipete provides fast audio visualization using native Go with no Python dependencies, including a bundled `ffmpeg` to support batch and server runs without host audio tooling.

## 🔍 Overview
- FFT so pretty, your ears will be jealous.
- Fast: native Go, no Python dependencies
- Universal input: WAV, MP3, or anything ffmpeg can handle
- Flexible output: PNG or JPEG, customizable dimensions
- The image includes `ffmpeg`, so batch and server runs do not depend on host audio tooling.

## 🧩 Visualization Modes and Palettes
| Mode / Palette | Description / Options |
| --- | --- |
| `spectrogram` | Time × frequency magnitude |
| `mel` | Perceptual frequency scale |
| `chroma` | 12-bin pitch class |
| `hpss` | Harmonic vs percussive separation |
| `selfsim` | Self-similarity matrix |
| `loudness` | Volume over time |
| `tempogram` | Tempo variation |
| `mfcc` | Timbre fingerprint |
| `flux` | Spectral change detection |
| Color Palettes | `classic`, `magma`, `inferno`, `viridis`, `gray`, `claw` |

## ⚙️ Key Details
- Auto-contrast: per-panel percentile normalization for readable heatmaps
- Combine modes: stack multiple visualizations in one grid image
- `--output`: Output path (default: input name + extension)
- `--format`: jpg or png (default: jpg)
- `--width`: Output width (default: 1920)
- `--height`: Output height (default: 1080)
- `--window`: FFT window size (default: 2048)
- `--hop`: Hop size (default: 512)
- `--min-freq`: Minimum frequency in Hz
- `--max-freq`: Maximum frequency in Hz
- `--start`: Start time in seconds
- `--duration`: Duration in seconds
- `--style`: Palette name
- `--viz`: Visualization list (repeatable or comma-separated)

#Go #Audio #Visualization #FFmpeg

---

*Source: [openclaw/songsee](https://github.com/openclaw/songsee)*
