---
title: "Open-Source Voice-First Computer-Use Harness Updates Agent Benchmark Results"
slug: "open-source-voice-first-computer-use-harness-updates-agent-benchmark-results"
description: "An open-source, local-first computer-use harness and agent development environment has detailed performance benchmarks and harness updates across multiple coding agents and realtime models."
date: 2026-12-18T22:09:11+05:30
tags: [OpenSource, AIAgents, CodingAgents, VoiceAI, Benchmarks]
categories: ["AI", "AI Agents", "Developer Tools", "Machine Learning"]
image: "https://avatars.githubusercontent.com/u/341013090?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Open-Source Voice-First Computer-Use Harness Updates Agent Benchmark Results

An open-source, local-first computer-use harness and agent development environment has detailed performance benchmarks and harness updates across multiple coding agents and realtime models.

## 🔍 Overview
Serving as an open-source alternative to OpenAI Skydive, the voice-first, cross-platform harness provides one voice for desktop actions and software coding agents.

Supported coding agents include:
- Claude Code
- Codex
- Gemini CLI
- Cursor
- GitHub Copilot
- Windsurf
- Cline
- Amp
- Qwen Code
- Goose
- OpenCode
- Pi

## ⚙️ Key details
The development environment includes the following core features:
- Per-session Git worktrees
- Persistent terminals
- In-place review
- Local, WSL, and remote host support
- No telemetry

## 📊 Benchmark results and updates
The voice-first 16-task suite achieved an overall result of 44/48 (92%). The breakdown by task category includes:

- **Screen reading (voice)**: 9/9 (100%)
- **Voice grounding (EN / noise / ZH)**: 9/9 (100%)
- **Multi-step tasks**: 6/6 (100%)
- **Tool calling (voice)**: 3/3 (100%)
- **Voice output**: 3/3 (100%)
- **Ambiguous instructions (voice)**: 8/9 (89%)
- **Visual grounding**: 6/9 (67%)
- **Interruption / recovery (probe)**: PASS 2/2
- **Text input (not scored)**: Native text turn supported

### 18 Dec 2026 harness update
An update on 18 Dec 2026 introduced a clarification prompt and a pre-action gate evaluated alongside models such as Qwen-Omni-Realtime, Gemini 4 Live, Doubao-Seed-Realtime-1.0, and OpenAI gpt-realtime-2.1:

- **Baseline scores**: Qwen recorded a baseline score of 36/48 (75%), while Gemini recorded 35/48 (73%, including two spoken-form 4821 answers). Doubao-Seed-Realtime-1.0 was not rerun and remains on baseline.
- **Ambiguity evaluation**: Ambiguity strict keyword scores were 8/9 for Qwen and 7/9 for Gemini. A semantic review counted two additional valid Gemini clarifications (9/9) with zero side effects.
- **Clear task execution**: Both Qwen and Gemini produced 0/39 false blocks on clear tasks.
- **Workspace grounder integration**: Qwen sessions auto-enable a Qwen 3.8 Omni grounder when a workspace and API key are configured (default prefer: 2–3/3 scroll-to-Launch; query-only require: 2/3), while Gemini remained at 1/3.

#OpenSource #AIAgents #CodingAgents #VoiceAI #Benchmarks

---

*Source: [icodehq/icode-dive](https://github.com/icodehq/icode-dive)*
