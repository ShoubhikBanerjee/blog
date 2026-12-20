---
title: "GPT Home: Run AI assistants on Raspberry Pi with LiteLLM"
slug: "gpt-home-run-ai-assistants-on-raspberry-pi-with-litellm"
description: "GPT Home is a new application built on the Raspberry Pi that leverages LiteLLM and LangGraph to enable AI interactions on local hardware."
date: 2026-12-20T22:07:03+05:30
tags: [RaspberryPi, LiteLLM, LangGraph, EdgeAI, Homelab]
categories: ["AI", "Edge Computing", "LLM Infrastructure", "Hardware Projects", "Developer Tools"]
image: "https://avatars.githubusercontent.com/u/23343173?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# GPT Home: Run AI assistants on Raspberry Pi with LiteLLM

GPT Home is a new application built on the Raspberry Pi that leverages LiteLLM and LangGraph to enable AI interactions on local hardware.

## 🧩 How it works
The system is built on the Raspberry Pi using LiteLLM and LangGraph. LiteLLM supports over 100 providers, including OpenAI, Anthropic, Google, and Cohere. When a Google API key is used and the LiteLLM speech engine is selected, speech functionality uses the native Gemini 3.8 Flash-Lite TTS API.

## ⚙️ Key details
The application runs on Linux systems via Docker, though the author only vouches for versions in the compatibility table. Users can plug in any USB or 3.5mm speaker or microphone supported by ALSA or PortAudio. All system dependencies, such as Docker and time sync, are installed automatically by the setup script. Powering the device requires a UPS or power supply with a battery; connecting the battery directly to the Raspberry Pi is not recommended.

| Component | Minimum Requirement | Recommended Requirement |
| :--- | :--- | :--- |
| Board | Raspberry Pi Zero 2 W | Raspberry Pi 4B / 5 |
| RAM | 512MB | 1GB+ |
| Storage | 16GB microSD | 32GB+ microSD |
| Operating System | Raspberry Pi OS Lite (64-bit) | Ubuntu Server (64-bit) |

#RaspberryPi #LiteLLM #LangGraph #EdgeAI #Homelab

---

*Source: [judahpaul16/gpt-home](https://github.com/judahpaul16/gpt-home)*
