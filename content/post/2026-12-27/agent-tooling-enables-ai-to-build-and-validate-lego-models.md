---
title: "Agent tooling enables AI to build and validate LEGO models"
slug: "agent-tooling-enables-ai-to-build-and-validate-lego-models"
description: "New agent tooling allows users to provide a model idea to an AI agent, which then builds and validates the design to produce an LDraw LEGO© model. The system is built with Astra and Opus 5.5, and..."
date: 2026-12-27T18:07:43+05:30
tags: [LEGO, AIagents, MuJoCo, 3DModeling, LDraw]
categories: ["AI", "AI Agents", "Computer Vision", "Simulation", "3D Modeling"]
image: "https://avatars.githubusercontent.com/u/6914284?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Agent tooling enables AI to build and validate LEGO models

New agent tooling allows users to provide a model idea to an AI agent, which then builds and validates the design to produce an LDraw LEGO© model. The system is built with Astra and Opus 5.5, and powered by Jev.

## 🔍 Overview
The workflow guides the AI agent through the construction process, resulting in a single `ai-NAME.mpd` file. The agent validates the model's physics via MuJoCo. The tooling supports noncommercial sharing and adaptation, provided there is attribution to the AI that authored the current model.

## 🧩 How it works
The agent utilizes semantic search with re-ranking backed by TypeSafe's Jev System One via `jev-rerank`. If a TypeSafe API key is not available, the agents fall back to a Full Text Search (FTS) strategy. The process exposes timings for each stage, including planning, tool execution, and thinking where the runtime allows it.

## ⚙️ Key details
- **Output formats**: The system generates xray mosaics, stills, and previews from different perspectives. A `prepare-glb.sh` converter script is provided to convert `.mpd` models into `.glb` format for use in Blender and other 3D and CAD editors.
- **Authorship**: The author is listed as Claude Code (Claude Sonnet 5.5, claude-sonnet-5-5).
- **Licensing**: Licensed under CC-BY-NC.

## 🚀 Availability
To build the Docker image, two sibling repos are required, including `ldraw-nova-docker`, which provides both Docker configuration and the web app. The first build requires approximately 5 GB of disk space. Everything goes inside the cloned folder, which is about 1.5 GB in size; nothing is installed system-wide, and the shell profile is not edited.

| Platform | Requirements & Notes |
| :--- | :--- |
| **macOS** | Apple silicon or Intel |
| **Linux** | x86_64 or arm64 |
| **Windows** | Through WSL2 with Ubuntu |

Users need Git, `curl`, `tar`, `unzip`, and network access. An AI agent that reads `AGENTS.md`, such as Claude Code or Codex, is required. LeoCAD must be installed separately, as the setup does not install it. LeoCAD requires an X display for rendering; headless machines on Linux and WSL2 need Xvfb.

**Local Access Endpoints:**
- `https://localhost:8443`: Needed for VR on Meta Quest 3. Uses a self-signed certificate.
- `http://localhost:8765`: Plain HTTP without certificate warnings. VR does not work over this port.
- Other devices on the network can access the app via the computer's IP (e.g., `https://192.168.1.20:8443`). The app has no login, so it should only be run on trusted networks.

#LEGO #AIagents #MuJoCo #3DModeling #LDraw

---

*Source: [anteloc/ldraw-nova](https://github.com/anteloc/ldraw-nova)*
