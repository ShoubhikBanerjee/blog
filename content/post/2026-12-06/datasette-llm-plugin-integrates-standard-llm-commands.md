---
title: "Datasette LLM plugin integrates standard LLM commands"
slug: "datasette-llm-plugin-integrates-standard-llm-commands"
description: "The `datasette-llm` plugin now adds a `datasette llm` sub-command to Datasette, making standard LLM commands available directly within the Datasette environment. This integration resolves a path..."
date: 2026-12-06T22:07:20+05:30
tags: [Datasette, LLM, CLI, DeveloperTools, API]
categories: ["AI", "Developer Tools", "Command Line", "Data", "AI Integration"]
author: "Shoubhik Banerjee"
draft: false
---

# Datasette LLM plugin integrates standard LLM commands

The `datasette-llm` plugin now adds a `datasette llm` sub-command to Datasette, making standard LLM commands available directly within the Datasette environment. This integration resolves a path issue where the `LLM` binary was not accessible when Datasette was installed via Homebrew or `uv tool install datasette`.

## 🧩 How it works
Installing the `datasette-llm` plugin automatically pulls in the `datasette-llm` dependency, which in turn pulls in the `LLM` tool. This chain ensures that the LLM functionality is bundled with the Datasette plugin installation.

## ⚙️ Key details
- The new sub-command allows users to configure API keys directly through Datasette.
- Example usage: `datasette llm keys set openai` (then paste the key).
- Previously, users had to invoke `LLM` directly, which could fail if `LLM` was not on the system `$PATH` due to specific installation methods.

| Command | Function |
|---|---|
| `datasette llm keys set openai` | Configures the OpenAI API key |

#Datasette #LLM #CLI #DeveloperTools #API

---

*Source: [Release: datasette-llm 0.2a0](https://simonwillison.net/2026/Dec/5/datasette-llm/)*
