---
title: "Datasette plugin enables offline AI agents using local llama.cpp models"
slug: "datasette-plugin-enables-offline-ai-agents-using-local-llama-cpp-models"
description: "Datasette now supports a new plugin called datasette-llama-server, which integrates local large language models into its Agent capabilities. This development allows users to run large models entirely..."
date: 2026-12-10T12:07:44+05:30
tags: [Datasette, LlamaCpp, LocalLLM, AIagents, Python]
categories: ["AI", "Large Language Models", "Developer Tools", "AI Agents", "Software Engineering"]
image: "https://img.youtube.com/vi/_cUd4W6HMXI/maxresdefault.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Datasette plugin enables offline AI agents using local llama.cpp models

Datasette now supports a new plugin called datasette-llama-server, which integrates local large language models into its Agent capabilities. This development allows users to run large models entirely offline once the model files are installed, leveraging the llama-server subprocess from the llama.cpp project.

## 🧩 How it works

The integration relies on the llama-server binary from the llama.cpp project, which serves GGUF models from Hugging Face. It provides an OpenAI-compatible API covering both chat completion and responses, alongside a JavaScript UI. The server exposes HTTP API endpoints for loading models and checking server status, which enables the Datasette plugin to manage the subprocess. 

When installed, Datasette gains a dedicated page for managing the llama-server subprocess. This interface allows users to select which models are loading and install new ones directly from Hugging Face.

## 🚀 Availability

For macOS users, a specific package called datasette-llama-server-mac is available. This plugin bundles the latest compiled macOS binary of llama-server, designed to start a working combination of Datasette, Datasette Agent, and llama-server with a single command.

The following command demonstrates how to start the server on a Mac using the `uvx` package manager:

```bash
uvx --with datasette-apps \
--with datasette-llama-server-mac \
--with datasette-agent \
datasette content.db --root --internal internal.db
```

A copy of the `content.db` database used for demonstrations can be retrieved via:

```bash
wget https://datasette.io/content.db
```

## 💡 Why it matters

A recent demonstration showed the plugin running two specific models on a Mac to explore data, answer questions, and build custom dashboards using Datasette Apps:

* **Qwen 3.5 4B**: A smaller model with a size of 2.7 GB.
* **Qwen 4 35B-A3B**: A larger model with a size of 58.8 GB.

Because these are local models, the entire workflow operates offline after the initial model installation. A full demo of this functionality is included in the latest Datasette Advent calendar video.

#Datasette #LlamaCpp #LocalLLM #AIagents #Python

---

*Source: [Running local LLMs like Qwen inside Datasette to analyze data and build custom apps (Advent Day 9)](https://simonwillison.net/2026/Dec/9/running-local-llms/)*
*Source: [Release: datasette-llama-server-mac 1.1.1a0](https://simonwillison.net/2026/Dec/9/datasette-llama-server-mac/)*
*Source: [Release: datasette-llama-server 0.1a0](https://simonwillison.net/2026/Dec/9/datasette-llama-server/)*
