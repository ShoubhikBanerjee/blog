---
title: "Open Skydive: Open-Source Rust Agent for Real-Time Computer Use"
slug: "open-skydive-open-source-rust-agent-for-real-time-computer-use"
description: "Open Skydive is an open-source, real-time computer-use agent written in Rust that runs on macOS, Linux (experimental), and Windows (early). Positioned as an open-source alternative to OpenAI Skydive,..."
date: 2026-12-25T06:07:43+05:30
tags: [OpenSkydive, AIAgents, Rust, OpenSource, ComputerUse]
categories: ["AI", "AI Agents", "Open Source", "Computer Vision", "Development Tools"]
image: "https://avatars.githubusercontent.com/u/87516554?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Open Skydive: Open-Source Rust Agent for Real-Time Computer Use

Open Skydive is an open-source, real-time computer-use agent written in Rust that runs on macOS, Linux (experimental), and Windows (early). Positioned as an open-source alternative to OpenAI Skydive, it lets you talk or type while it sees your screen, clicks, types, and talks back.

## 🔍 Overview

- Open-source alternative to OpenAI Skydive
- Written in Rust; real-time computer-use agent
- Platforms: macOS (primary), Linux (experimental), Windows (early)
- Live voice and screen video streamed to Gemini Live / OpenAI Realtime
- 42 ms on-device reflexes
- Model-agnostic: Ollama, OpenAI, Claude, Hermes, Qwen-VL
- Supports skills and MCP

## 🧩 How it works

- Talk or type; the agent sees your screen, clicks, types, and talks back.
- On your phone: open one link and you have your Mac — the whole screen live, a voice call with the agent, a chat box for tasks, Approve / Cancel for risky steps, taps that click, and the Mac's sound.
- Runs in the phone's browser with nothing to install; reaches your Mac over your own Tailscale network from anywhere and keeps working with the lid closed.
- For now it sees the screen only as an image.
- On Linux, AT-SPI provides the same named buttons and fields as macOS Accessibility in the focused window, through one shared core.
- Clicks, typing, capture, and takeover on Hyprland (Wayland), contributed by Satish Ramteare.
- Ask for a model and it writes a Blender Python script, builds it, and opens the result.

## ⚙️ Key details

| Feature | Detail |
|---|---|
| Bench tasks | `--bench-tasks` runs 14 small tasks (forms, menus, drag and drop, a long list, sending a message) in test windows that judge the result; `scripts/bench-tasks-docker.sh` runs it on a Linux desktop in Docker |
| Bench result | First run found why GLM-5.4 with text tool tags failed every task; with the fixes it passes 28 of 28 |
| Retry logic | On 429, 529, a server error, or a dropped connection before a reply, retries up to three times (after 1, 2, and 4 s, or the wait the server asks for) and says so in the chat |
| Stop | Stop still stops it at once |
| Terminal commands | Can show each terminal command before running it, with a countdown or waiting for your OK. Off by default: Settings › Behavior › Terminal commands |
| Speech fallback | If a speech server fails, the system voice reads the reply and the chat says why |
| CI | Builds, lints, and tests on Windows in CI; chat shows Ctrl shortcuts there |
| Decision model (Jev) | Checks every click by name; when rules are unsure, Jev settles the click in about a tenth of a second — picks the element meant, finds icons nothing names on the screenshot, checks the screen before an unconfirmed done. Enable in Settings → Decision model (Jev): tick the box, paste the key, Save key, Save. Without a key, nothing changes and the rules decide |
| TypeSafe key | For the best click accuracy, add a TypeSafe key |

A note on vision models: they name controls well but point at them badly, which is where the name-based click checking and Jev decision layer come in.

## 🚀 Availability

- macOS 12.3 or later
- Latest stable Rust toolchain
- Linux: experimental
- Windows: early
- Remote access via Tailscale (phone or any device)
- Phone: runs in the browser, no install required

## 💡 Why it matters

Open Skydive brings a real-time, model-agnostic computer-use agent to the open-source community, filling the role of OpenAI Skydive with a Rust codebase that supports multiple model providers, accessibility integrations on both macOS and Linux, and remote operation from a phone. The inclusion of structured bench tasks, a configurable decision layer (Jev), and community contributions such as Wayland/Hyprland support makes it a practical tool for developers and accessibility-focused users alike.

#OpenSkydive #AIAgents #Rust #OpenSource #ComputerUse

---

*Source: [Rikinshah787/open-skydive](https://github.com/Rikinshah787/open-skydive)*
