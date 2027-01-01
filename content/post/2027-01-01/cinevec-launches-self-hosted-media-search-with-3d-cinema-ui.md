---
title: "CineVec Launches Self-Hosted Media Search with 3D Cinema UI"
slug: "cinevec-launches-self-hosted-media-search-with-3d-cinema-ui"
description: "CineVec is a self-hosted home media library search engine featuring a 3D cinema interface and an extensible plugin marketplace. The tool is designed to help users find specific moments in video files..."
date: 2027-01-01T22:07:17+05:30
tags: [CineVec, SelfHosted, MediaSearch, ComputerVision, WebGL]
categories: ["AI", "Search & Retrieval", "Multimedia", "Self-Hosted Tools", "Computer Vision"]
image: "https://avatars.githubusercontent.com/u/142816296?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# CineVec Launches Self-Hosted Media Search with 3D Cinema UI

CineVec is a self-hosted home media library search engine featuring a 3D cinema interface and an extensible plugin marketplace. The tool is designed to help users find specific moments in video files without manually scrubbing through lengthy footage.

## 🧩 How it Works

Users can locate exact video timestamps using multiple input methods:
*   **Natural Language:** Describe a scene in plain English or over 100 other languages.
*   **Visual Search:** Paste a screenshot using `Ctrl+V` or drag and drop images.
*   **Face Clustering:** Combine faces with visual descriptions using Union, Intersection, or Exclude logic alongside text semantics.
*   **Instant Tags:** Search by filenames or tags.

The system returns matches down to the exact second (e.g., 00:05). Clicking a result launches a 96vw Cinema Screening Room that starts playback at that precise frame. The interface allows users to swipe through matches in a 3D corridor or toggle to a 4-column or 6-column Filmstrip Grid. The grid includes top-right video duration badges and allows for hover keyframe scrubbing to preview clips without opening the full player.

## ⚙️ Key Details

CineVec runs out of the box with embedded SQLite and Milvus Lite, requiring no extra ports or environment variables. It operates within an isolated data directory and supports one-click clean uninstallation.

| Feature | Description |
| :--- | :--- |
| Zero-Retention Mode | Keeps lightweight previews and vectors without duplicating large NAS/S3 originals |
| Hardware Telemetry | Live monitoring of CPU, RAM, and GPU usage across a 4-stage pipeline |
| Privacy Shortcuts | Alt+B for Safe Blur (hover to peek) and Alt+P for Boss Mode |
| Plugin Center | Install community or custom plugins via GitHub registry.json URL or local .zip files |
| Player Controls | Frame stepping, speed/volume memory, resume playback, and collections |
| Pause Actions | Find Similar, Set Cover, or Save PNG from the pause frame |

## 💡 Why It Matters

This development provides a local-first solution for semantic video retrieval, eliminating the need for cloud dependencies while maintaining granular control over media libraries. The inclusion of a WebGL 3D screening room offers a distinct visual environment for navigating search results.

#CineVec #SelfHosted #MediaSearch #ComputerVision #WebGL

---

*Source: [Chillwinner/Cinevec](https://github.com/Chillwinner/Cinevec)*
