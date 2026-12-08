---
title: "LLM Gains Reasoning Support and OpenAI Endpoint Integration"
slug: "llm-gains-reasoning-support-and-openai-endpoint-integration"
description: "LLM, a command-line tool for working with large language models, has updated its feature set in version 0.32. These updates, released in August, introduce support for displaying reasoning tokens and..."
date: 2026-12-08T12:11:16+05:30
tags: [LLM, Datasette, OpenAI, CommandLine, Reasoning]
categories: ["AI", "Developer Tools", "Large Language Models", "Software Updates", "Artificial Intelligence"]
image: "https://img.youtube.com/vi/Sseapp4W3yk/maxresdefault.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# LLM Gains Reasoning Support and OpenAI Endpoint Integration

LLM, a command-line tool for working with large language models, has updated its feature set in version 0.32. These updates, released in August, introduce support for displaying reasoning tokens and a new command for interacting with OpenAI-compatible APIs. The developments were highlighted in a recent Datasette Advent Day video, which expanded the series to include projects from the wider Datasette ecosystem.

## 🔍 Overview

The primary updates to LLM in this release cycle focus on two major capabilities:

- **Reasoning Support**: LLM can now display reasoning tokens from models as grey text on standard error. These tokens are also logged and made available through the Python API.
- **OpenAI-Compatible Endpoints**: A new `llm openai endpoint` command allows users to run prompts against any OpenAI-compatible API endpoint in a single command.

## 🧩 How it works

The `llm openai endpoint` command is designed for flexibility, allowing users to point the tool at various local or remote servers that support the OpenAI API format. According to the evidence, this can be executed without a prior installation of LLM by utilizing `uvx`. 

An example command structure for running a local model is:

```bash
uvx llm openai endpoint http://localhost:8080/v1 \
  --model Qwen4-35B-A3B \
  'describe this photo' -a pelicans.jpg --responses
```

This specific example uses `llama-server` to run Qwen 4 35B-A3B locally to describe a photograph of pelicans.

## ⚙️ Key details

| Feature | Functionality |
| :--- | :--- |
| Reasoning tokens | Displayed as grey text on standard error; logged and available via Python API |
| `llm openai endpoint` | Runs prompts against any OpenAI-compatible API endpoint |
| `uvx` integration | Allows execution of LLM commands without pre-installation |

Additionally, the Datasette ecosystem saw a related update to `datasette-llm`. A new interface was added to `datasette-llm` that allows users to manage which models are available within LLM and for which purposes they are used.

#LLM #Datasette #OpenAI #CommandLine #Reasoning

---

*Source: [The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7)](https://simonwillison.net/2026/Dec/7/llm/)*
