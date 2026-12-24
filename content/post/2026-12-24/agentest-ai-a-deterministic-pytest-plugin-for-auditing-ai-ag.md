---
title: "agentest-ai: A Deterministic Pytest Plugin for Auditing AI Agent Traces"
slug: "agentest-ai-a-deterministic-pytest-plugin-for-auditing-ai-agent-traces"
description: "A new open-source project called agentest-ai provides a deterministic way to verify the actions of AI agents using recorded traces. Developed by Dr. Srinivas Padmanabhuni of AiEnsured, the tool..."
date: 2026-12-24T18:08:30+05:30
tags: [AIagents, DevTools, Testing, OpenSource]
categories: ["AI", "AI Agents", "Developer Tools", "Software Testing", "Open Source"]
image: "https://avatars.githubusercontent.com/u/109285560?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# agentest-ai: A Deterministic Pytest Plugin for Auditing AI Agent Traces

A new open-source project called agentest-ai provides a deterministic way to verify the actions of AI agents using recorded traces. Developed by Dr. Srinivas Padmanabhuni of AiEnsured, the tool operates offline and without an LLM judge, allowing developers to check if agents actually completed tasks successfully without unearned claims or unauthorized behavior.

## 🔍 Overview
agentest is an open-source, Apache-2.0 licensed evaluation framework for AI agents that checks what they actually did based on recorded traces. It is built by Dr. Srinivas Padmanabhuni (AiEnsured) and focuses on rule-based testing rather than probabilistic judgment. The system is designed to be deterministic and offline, ensuring consistent results without requiring API keys or network access.

## 🧩 How It Works
The tool functions as a pytest plugin that analyzes OpenTelemetry GenAI traces, A2A AgentCards, and MCP tool lists. It runs rule-based tests on the trace of a tool-using agent to identify specific issues. Because it relies on deterministic rules, there is no LLM acting as a judge in the verification process.

Key checks include:
* Unearned success claims
* Unauthorized tool calls
* Prompt injection
* Personal data (PII) leaks

For example, in a bundled demo involving a refill bot, agentest catches a scenario where a buggy assistant claims "Done - your refill has been placed successfully" despite the recorded end state showing no approval. This mismatch causes the check to fail, exiting with code 1.

## ⚙️ Key Details
Integration with existing workflows is straightforward. The PyPI package is named `agentest-ai`, distinct from the general name `agentest`. Installation requires Python 3.11 or newer and can be performed via `pip install agentest-ai`. Once installed, pytest loads the agentest plugin automatically without needing manual enabling.

| Component | Description |
| :--- | :--- |
| Package | `agentest-ai` on PyPI |
| Developer | Dr. Srinivas Padmanabhuni (AiEnsured) |
| License | Apache-2.0 |
| Requirements | Python 3.11 or newer; no API key or network access |
| Method | Offline, deterministic, rule-based tests on recorded traces |

## 🚀 Availability
Users can access the project through GitHub and install it directly via pip. The tool includes an import feature that allows converting exports from various tracing tools into the required format (`out.otlp.json`). For continuous integration, a GitHub Actions job can be added using `srpadmanabhuni/agentest-action@v1`, which will fail the build if any check fails. Additionally, an MCP server is available to allow coding agents to check traces directly.

#AIagents #DevTools #Testing #OpenSource

---

*Source: [srpadmanabhuni/agentest](https://github.com/srpadmanabhuni/agentest)*
