---
title: "Hermes Agent gains 7-layer local memory OS and 60 bug fixes"
slug: "hermes-agent-gains-7-layer-local-memory-os-and-60-bug-fixes"
description: "Hermes Agent has received a new 7-layer memory operating system alongside 60 commits of defect fixes since version 0.2.0, establishing persistent, locally-run memory infrastructure that works with..."
date: 2026-12-10T22:09:02+05:30
tags: [HermesAgent, MemoryOS, LocalLLM, Qdrant, BugFixes]
categories: ["AI", "AI Agents", "Memory Management", "Local Development", "Software Engineering"]
image: "https://avatars.githubusercontent.com/u/242654945?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Hermes Agent gains 7-layer local memory OS and 60 bug fixes

Hermes Agent has received a new 7-layer memory operating system alongside 60 commits of defect fixes since version 0.2.0, establishing persistent, locally-run memory infrastructure that works with any LLM provider.

## 🧩 How it works
The memory infrastructure runs entirely on the local machine and supports any LLM provider, including OpenRouter, OpenAI, Anthropic, Ollama, or local models. The system utilizes a 7-layer architecture that includes:
- Persistent memory with Qdrant
- Structured facts with trust scoring
- Fabric recall
- Auto-curated wiki
- Automatic, intelligent context injection
- Semantic search across every conversation
- A self-curating wiki pipeline

## ⚙️ Key details
The update addresses specific technical defects and improves setup reliability. Notable fixes include:
- The worker no longer crash-loops when the collection name is a Qdrant alias. It now asks Qdrant whether the name exists rather than checking against a list of real collections that excludes aliases.
- `scripts/bulk_wiki_ingest.py` now uses the configured embedding backend. It previously ignored `EMBEDDING_API_BASE`, `EMBEDDING_API_KEY`, and `EMBEDDING_DIMS`, causing bulk ingestion to always call OpenRouter with 4096 dimensions even when a local model was used. It now follows the worker's settings, and a local endpoint requires no key.
- The wiki path guard uses `Path.is_relative_to`, preventing sibling paths such as `/wiki-shared` from passing validation.
- The Redis password no longer shows in `docker inspect`, and every direct Qdrant call now sends the API key.
- An empty Qdrant or Redis secret no longer switches authentication on by accident.
- `setup.sh` works on a clean Ubuntu 24.04 without pip or sudo, supporting both the older Hermes layout and Hermes v1.0 (uv and the interpreter under `~/.hermes/tools`).
- With no embedding key and no local endpoint, the system stops and explains how to fix it instead of reporting success with a worker that refuses every job.
- A second run keeps the worker's endpoints instead of handing it the host-only 127.0.0.1 form.
- Icarus is enabled on Hermes 0.21+, where user plugins are opt-in.
- The installer no longer hangs on `hermes gateway restart` and accepts a ZIP or tarball checkout.

## 💡 Why it matters
This update removes vendor lock-in and memory subscription requirements by keeping all memory infrastructure local. Every defect listed in the acceptance review was reproduced first, then fixed and re-tested, most of them on clean disposable machines through the documented install path.

#HermesAgent #MemoryOS #LocalLLM #Qdrant #BugFixes

---

*Source: [ClaudioDrews/memory-os](https://github.com/ClaudioDrews/memory-os)*
