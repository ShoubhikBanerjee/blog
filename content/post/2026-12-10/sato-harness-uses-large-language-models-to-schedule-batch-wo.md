---
title: "SATO Harness Uses Large Language Models to Schedule Batch Work Orders"
slug: "sato-harness-uses-large-language-models-to-schedule-batch-work-orders"
description: "Researchers have developed SOPs through AI To Orders (SATO), a scheduling harness for general-purpose large language models (LLMs) that assigns one worker's setup phase across multiple batches."
date: 2026-12-10T18:17:30+05:30
tags: [AI, LLM, Scheduling, SATO, Automation]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Process Automation", "Operations Research"]
author: "Shoubhik Banerjee"
draft: false
---

# SATO Harness Uses Large Language Models to Schedule Batch Work Orders

Researchers have developed SOPs through AI To Orders (SATO), a scheduling harness for general-purpose large language models (LLMs) that assigns one worker's setup phase across multiple batches.

## 🔍 Overview

Standard operating procedures (SOPs) outline individual processes, but assigning work across multiple batches requires decisions regarding when a worker can switch tasks and where each batch can safely pause. SATO addresses this challenge by enabling LLMs to make these scheduling decisions.

## 🧩 How it works

- **Option Identification:** SATO uses reviewed SOP nodes and requested batch counts to identify shift options that preserve a feasible continuation.
- **Work Order Translation:** The harness translates model selections into batch-specific work orders.
- **Offline Reproducibility:** The published harness reproduces each recorded schedule and its Gantt chart offline using five model selections and the reviewed node registry.

## ⚙️ Key details

The system was evaluated using a solid-state fermentation setup as an example:

- **Workload:** Scheduled 11 batches comprising 241 node instances and 37 hours and 40 minutes of hands-on labor.
- **Eight-Hour Shift Limit:** Incorporating an approved overnight pause reduced the required schedule from six shifts to five.
- **Nine-Hour Shift Limit:** Three model variants achieved the same five-shift workload allocation:

| Model Variant | Shift Limit | Allocation Result |
| --- | --- | --- |
| DeepSeek (Standard mode) | 9 hours | 5 shifts |
| DeepSeek (Reasoning mode) | 9 hours | 5 shifts |
| Qwen | 9 hours | 5 shifts |

## 💡 Why it matters

Completing the setup before the weekend shortened the window over which electricity for the setup phase is attributed. Re-distributing this continuous load across time-of-use bands lowered attributed electricity costs by 39.0% to 39.8% across four city tariff scenarios. This outcome is categorized as a demand-side time-of-use allocation rather than a measured energy saving, making the percentage cost reduction independent of the assumed load composition or specific price placement.

#AI #LLM #Scheduling #SATO #Automation

---

*Source: [SATO: A Scheduling Harness for Turning SOPs into Single-Worker Work Orders](https://arxiv.org/abs/2612.14434v1)*
