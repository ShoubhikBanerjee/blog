---
title: "GenMedia Creative Studio offers Google Cloud AI agent tools"
slug: "genmedia-creative-studio-offers-google-cloud-ai-agent-tools"
description: "GenMedia Creative Studio (GMCS) is a new open-source project that unifies an interactive web studio and an agent tools palette for Google Cloud AI generative media models. The project is in a NEW..."
date: 2026-12-30T12:10:15+05:30
tags: [GoogleCloud, Gemini, MCP, AIAgents, GenerativeAI]
categories: ["AI", "AI Agents", "Generative AI", "Developer Tools", "Cloud Computing"]
image: "https://avatars.githubusercontent.com/u/2810941?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# GenMedia Creative Studio offers Google Cloud AI agent tools

GenMedia Creative Studio (GMCS) is a new open-source project that unifies an interactive web studio and an agent tools palette for Google Cloud AI generative media models. The project is in a NEW status, indicating it is the first time this development has been seen. It is explicitly not an officially supported Google product, is not eligible for the Google Open Source Software Vulnerability Rewards Program, and is intended for demonstration purposes only rather than production use.

## 🔍 Overview

The project is evolving into a dual-pillar layout that provides equal top-level footing to two main components:
- **GMCS Agent Tools**: A palette including MCP servers, Agent Skills, and Agent Plugins.
- **Creative Studio Web App**: An interactive browser studio built on Mesop and FastAPI.

The repository supports Python 3.14+ and is licensed under Apache 2.0. The web application can be started locally using `uv sync && uv run main.py`. Deployment options include Terraform integrated with Identity and Access Management (IAP) on Cloud Run or Google Kubernetes Engine (GKE).

## 🧩 How it works

The Agent Tools pillar gives AI coding agents and harnesses direct access to Google Cloud AI generative media APIs. All tools authenticate via Google Cloud Application Default Credentials (`gcloud auth application-default login`) and the `GOOGLE_CLOUD_PROJECT` environment variable. The system integrates with the following models and tools:
- Gemini
- Gemini Omni
- Veo
- Nano Banana
- Lyria
- Gemini TTS
- Chirp 3
- Gemini Transcribe
- Chirp 3 HD
- Optional local AVTool

The Creative Studio Web App enables interactive workflows for video, image, music, and speech. It includes multi-step creative workflows such as:
- Storyboarder
- Shop the Look
- Virtual Try-On (VTO)
- Interior Design

Additionally, the web app features a shared Asset Library and OSCAL compliance features.

## ⚙️ Key details

The Agent Tools component includes specific resources published for cross-harness compatibility:
- **MCP Servers**: 7 Official MCP Registry servers published as multi-arch (linux/amd64, linux/arm64) STDIO containers on GHCR (`ghcr.io/googlecloudplatform/genmedia-*`).
- **Agent Skills**: 11 cross-harness Agent Skills available on agentskills.io, including 6 bundled creative workflow skills.
- **Agent Plugins**: A Claude Code Agent Plugin.
- **Config Generator**: A 9-harness config generator that produces ready-to-paste JSON, TOML, YAML, or native CLI commands for Claude Code, OpenAI Codex, Opencode, Pi, Rovo CLI, Hermes, DeepSeek Harness, Gemini CLI, and Antigravity.

The Go MCP server source is maintained at `experiments/mcp-genmedia/mcp-genmedia-go/` to preserve Go module import paths and release URLs. Docker OCI images for the MCP servers are provided, removing the need for a Go toolchain. An `experiments/agent_tools/` directory is kept as a transition placeholder during a soak window. A Documentation Hub is available at https://googlecloudplatform.github.io/genmedia-creative-studio/.

#GoogleCloud #Gemini #MCP #AIAgents #GenerativeAI

---

*Source: [GoogleCloudPlatform/genmedia-creative-studio](https://github.com/GoogleCloudPlatform/genmedia-creative-studio)*
