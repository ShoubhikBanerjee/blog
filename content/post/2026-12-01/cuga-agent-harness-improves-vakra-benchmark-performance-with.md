---
title: "CUGA agent harness improves VAKRA benchmark performance with open-source updates"
slug: "cuga-agent-harness-improves-vakra-benchmark-performance-with-open-source-updates"
description: "An update to the open-source CUGA agent improved its performance on the VAKRA benchmark by enhancing the agent harness rather than changing the underlying model. Using GPT-OSS-120B, the updated CUGA..."
date: 2026-12-01T22:12:08+05:30
tags: [AIagents, OpenSource, LLMAgents, Benchmarking, GPTOSS120B]
categories: ["AI", "AI Agents", "Open Source", "Machine Learning", "Enterprise AI"]
image: "https://cdn-uploads.huggingface.co/production/uploads/648aad9d4b0743d63f8b4c7f/OFJ9xeeZWJLjyj_G7Gh2e.png"
author: "Shoubhik Banerjee"
draft: false
---

# CUGA agent harness improves VAKRA benchmark performance with open-source updates

An update to the open-source CUGA agent improved its performance on the VAKRA benchmark by enhancing the agent harness rather than changing the underlying model. Using GPT-OSS-120B, the updated CUGA now outperforms a LangGraph ReAct agent across all four VAKRA capabilities. This development is significant for enterprises that must use open-weight models in the 100B range for cost, privacy, or on-premises deployment reasons, as these models often struggle to select from large catalogs of similar tools.

## 🧩 How it works
The core of the update involves three reusable configuration options for the agent harness, which controls what the model sees, how it calls tools, and how it provides the final answer:

*   **Native function calling:** A second execution mode added alongside code-first execution. In this mode, the agent makes one real tool call, examines the result, and selects the next call. This prevents the issue seen in code-first mode, where the agent writes a Python script in advance and commits to a chain of tool calls without inspecting intermediate results. For example, in a multihop task, the code-first mode might pass an entire record to a second tool instead of extracting the specific country name returned by the first tool. Function calling broke the ceiling on multihop tasks, contributing an estimated 45% of the overall gain.
*   **Configurable shortlister:** Reduces the tool catalog to a small set of candidates before model selection. This addresses the difficulty models face when selecting from hundreds of tools with similar names and schemas. Users can choose from built-in strategies or plug in their own:
    *   `llm`: The model picks the tools (default).
    *   `embedding`: A fast similarity search requiring no model call.
    *   `hybrid`: Similarity search shortens the list, then the model picks.
    
    This component accounts for an estimated 30% of the performance gain.
*   **Final-answer pipeline:** A controlled step that produces a strict output format with deterministic cleanup and retry gates. It ensures the agent provides a scorable answer even if the run fails before finishing. This contributes an estimated 20% of the gain.

Smaller changes account for the remaining 5% of the improvement.

## ⚙️ Key details
VAKRA scores enterprise agents on four capabilities: business intelligence (BI) APIs, Tool Selection tasks, multihop tasks, and multihop tasks across many sources under policy. To ensure a fair comparison, the updated CUGA was compared against a reference LangGraph ReAct agent using the same GPT-OSS-120B model.

| Task Capability | Reference Agent Success Rate | CUGA Success Rate |
| :--- | :--- | :--- |
| Tool Selection tasks | 50.5% | 12%* |
| Multihop tasks | 25.1% | 52.8% |

*Note: The evidence states that on a sample of tasks, CUGA solved 12% of Tool Selection tasks and 19% of multihop tasks initially, but later states that on multihop tasks, its success rate increased from 19% to 52.8%. The reference agent solved 50.5% and 25.1% respectively. The table above reflects the specific comparison points mentioned for the reference agent and the final improved multihop rate, and the initial sample rate for tool selection. The evidence notes that CUGA now outperforms the LangGraph ReAct agent across all four VAKRA capabilities. 

All improvements are open source, with VAKRA-specific integration kept in a separate adapter.

![figure](https://cdn-uploads.huggingface.co/production/uploads/648aad9d4b0743d63f8b4c7f/gYGDH6W48Px9-7O-F_fqO.png)

#AIagents #OpenSource #LLMAgents #Benchmarking #GPT-OSS-120B

---

*Source: [Harness Engineering Through Configuration: What VAKRA Taught CUGA](https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra)*
