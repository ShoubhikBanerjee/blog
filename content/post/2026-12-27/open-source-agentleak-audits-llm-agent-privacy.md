---
title: "Open-source AgentLeak Audits LLM Agent Privacy"
slug: "open-source-agentleak-audits-llm-agent-privacy"
description: "Open-source tool AgentLeak now provides comprehensive privacy testing for LLM agents and multi‑agent systems, auditing every channel of an agent’s execution trace."
date: 2026-12-27T18:07:43+05:30
tags: [OpenSource, AIPrivacy, LLMAgents, CI, Python]
categories: ["AI", "Machine Learning", "AI Agents", "Privacy", "Software Engineering"]
image: "https://avatars.githubusercontent.com/u/220980?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Open-source AgentLeak Audits LLM Agent Privacy

Open-source tool AgentLeak now provides comprehensive privacy testing for LLM agents and multi‑agent systems, auditing every channel of an agent’s execution trace.

## 🔍 Overview

- Open-source privacy testing for LLM agents and multi‑agent systems.
- Detects data leaks across tool calls, shared memory, inter‑agent messages, logs, and generated files.
- Produces redacted reports and CI gates.

## 🧩 How it works

AgentLeak audits the entire execution trace, channel by channel. It reports exactly what data left an agent, through which channel, and which channels need fixing first. Output filters and answer‑level evaluations never inspect internal channels, so leaks can remain hidden if only the final answer is checked.

## ⚙️ Key details

| Channel | Description |
|---------|-------------|
| Tool calls & responses | Calls to external APIs and their responses |
| Shared memory | Data stored in shared memory between agents |
| Inter‑agent messages | Messages exchanged between agents |
| Logs | Log lines written during execution |
| Generated files | Files created by the agent |
| User input | Input supplied by the user |
| Final answer | The answer returned to the user |

- Deterministic scoring: pass/fail or model opinion.
- AgentRisk Risk Index: a closed‑form value in [0, 1], reproducible to the digit.
- Runs locally: no LLM, no network, no telemetry in the core.
- Release control: manual review, CLI exit code, pytest marker, GitHub Action, SARIF, PR comment.

## 🚀 Availability

- PyPI package `agentleak`.
- Install in a fresh Python 3.10+ environment:

```
pip install agentleak
agentleak init
agentleak run --scenario healthcare_patient_summary --output reports --format json
```

- Sample uses synthetic data, no API key required.
- Generates a JSON report (`reports/run_healthcare_001.json`) with leak paths and per‑channel risk.

## 💡 Why it matters

- An agent can return a perfectly clean final answer while leaking sensitive data in internal channels (e.g., a health record in shared memory, a card number in a log line, a customer address in a message).
- A check of the answer alone would miss these leaks; AgentLeak uncovers them.
- In a sample run, 4 of 8 sensitive values leaked through shared memory, messages, logs, and tool calls, yet the final answer was clean and the run was blocked with exit code 1.
- The tool reported a Risk Index of **0.440**, guiding developers on where to focus fixes.

#OpenSource #AIPrivacy #LLMAgents #CI #Python

---

*Source: [yagobski/agentleak](https://github.com/yagobski/agentleak)*
