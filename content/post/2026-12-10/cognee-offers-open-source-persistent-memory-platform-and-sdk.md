---
title: "Cognee Offers Open-Source Persistent Memory Platform and SDK for AI Agents"
slug: "cognee-offers-open-source-persistent-memory-platform-and-sdk-for-ai-agents"
description: "Cognee is a free, open-source AI memory platform and SDK designed to provide AI agents with persistent long-term memory across sessions. The system turns documents, code, tickets, and conversations..."
date: 2026-12-10T22:09:02+05:30
tags: [Cognee, OpenSource, AIAgents, KnowledgeGraph, Python]
categories: ["AI", "Artificial Intelligence", "AI Agents", "Open Source", "Software Development"]
image: "https://avatars.githubusercontent.com/u/125468716?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Cognee Offers Open-Source Persistent Memory Platform and SDK for AI Agents

Cognee is a free, open-source AI memory platform and SDK designed to provide AI agents with persistent long-term memory across sessions. The system turns documents, code, tickets, and conversations into a self-hosted knowledge graph that agents can search and reuse.

## 🔍 Overview

Cognee enables teams to build a shared memory system, referred to as a Company Brain, which connects agent work, decisions, and implementations. Its core capabilities include:

* Retaining project context, past decisions, fixes, and learned rules across runs.
* Distilling useful session lessons into durable knowledge that subsequent sessions can retrieve.
* Grounding agents in specific domains using custom data models and ontologies to structure entities and relationships.

## 🧩 How it works

Cognee's API provides four primary operations: `remember`, `recall`, `forget`, and `improve`. Memory is handled through two distinct storage mechanisms:

| Storage Type | Description |
| --- | --- |
| Knowledge Graph | Stores data permanently by running add, cognify, and improve operations. |
| Session Memory | Operates as a fast cache that syncs to the knowledge graph in the background. |

## ⚙️ Key details

* **System Requirements:** Requires Python version 3.10–3.14.
* **Configuration:** Cognee reads `.env` files on import from the working directory or any parent directory.
* **Execution Options:** Runs using an LLM API key, or for free on a CPU using small local models.
* **Supported Providers:** Compatible with Anthropic, Gemini, Azure OpenAI, AWS Bedrock, Ollama, OpenRouter, and other OpenAI-compatible endpoints.

#Cognee #OpenSource #AIAgents #KnowledgeGraph #Python

---

*Source: [topoteretes/cognee](https://github.com/topoteretes/cognee)*
