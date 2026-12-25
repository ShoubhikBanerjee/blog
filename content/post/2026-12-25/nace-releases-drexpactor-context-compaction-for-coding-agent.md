---
title: "Nace Releases Drexpactor: Context Compaction for Coding Agents Without Summarisation"
slug: "nace-releases-drexpactor-context-compaction-for-coding-agents-without-summarisation"
description: "Nace has released Drexpactor, a context-compaction tool for coding agents that skips the usual LLM summary step. Instead of having the model rewrite what it has seen, Drexpactor reads the full..."
date: 2026-12-25T12:08:06+05:30
tags: [Nace, Drexpactor, CodingAgents, ContextCompaction, AIDecisionModels]
categories: ["AI", "AI Agents", "Developer Tools", "Machine Learning", "Large Language Models"]
image: "https://avatars.githubusercontent.com/u/167709996?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Nace Releases Drexpactor: Context Compaction for Coding Agents Without Summarisation

Nace has released Drexpactor, a context-compaction tool for coding agents that skips the usual LLM summary step. Instead of having the model rewrite what it has seen, Drexpactor reads the full session with Nace's decision model Drex and marks each tool output as needed, gist, or dead — then cuts the session to a size the user sets, leaving what remains word for word.

## 🔍 Overview

When a coding agent fills its context window, the standard approach is to call the model to write a summary and continue from that. Whatever the summary left out is gone for good. Drexpactor takes a different path: it does not summarise. It uses Drex — Nace's decision model, ranked first of 42 on the Artificial Analysis Decision Index as of 24 Dec 2026 — to judge every piece of the session in a single request.

## 🧩 How It Works

Drex, described as a pixel T-rex, reads the entire session in one request and marks every tool output piece by piece:

- **Needed again** – the passage stays word for word; Drex hops over it.
- **Gist is enough** – Drex bites the output down to its head (a shortened version).
- **Dead** – the tool call is eaten whole and removed.

The session is cut to the size the user sets. Nothing is rewritten, so what remains is exact. Each cut leaves a short note with its line numbers in an on-disk archive that retains the whole session.

When the agent later needs something that was cut, it asks a plain recall question. Drex reads the whole session again with that question in hand and returns the passages that answer it, dropping them back into the active context.

In a scripted example, a session closes up to 67K tokens (under a 35% budget), then the agent asks recall where `MAX_RETRY` is set and Drex fetches that passage from the archive.

## ⚙️ Key Details

- A compaction takes 3 to 4 seconds and costs about $0.004.
- On 80 held-out sessions at a 35% budget, the agent still answers 90% of what it knew; keeping only the newest turns answers 77%.
- Against Intern's own LLM summary, the cut is level in accuracy at one-fiftieth of the cost.

### Supported Agents

| Agent | How the cut is applied |
|---|---|
| pi | The cut is the compaction; the agent writes no summary at all |
| OpenCode | The cut is the compaction; the agent writes no summary at all |
| Hermes Agent | The cut is the compaction; the agent writes no summary at all |
| OpenHands Software Agent SDK | The cut is the compaction; the agent writes no summary at all |
| mini-swe-agent | The cut is what the model is sent; the trajectory keeps every message |

For OpenCode 2, add the plugin via `opencode.json` (in `~/.config/opencode/opencode.json` or a project-level file) as `{ "plugins": ["@nace-ai/drexpactor"] }`. OpenCode 1 uses `{ "plugin": ["@nace-ai/drexpactor"] }`.

## 🚀 Availability

Sign in at `https://console.nace.ai/dashboard` and create an API key under API Keys. New accounts start with a $5 credit, which covers roughly a thousand compactions or recalls of a 120K-token session.

#Nace #Drexpactor #CodingAgents #ContextCompaction #AIDecisionModels

---

*Source: [nace-ai/drexpactor](https://github.com/nace-ai/drexpactor)*
