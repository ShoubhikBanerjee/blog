---
title: "Benchmarking AI Guardrail Models: Gemini, Jev, and Clef Performance Comparison"
slug: "benchmarking-ai-guardrail-models-gemini-jev-and-clef-performance-comparison"
description: "A new study evaluates three AI guardrail models—Gemini, Jev, and Clef—on their ability to distinguish legitimate tool calls from hijacked attacks. The research analyzes performance across public..."
date: 2026-12-10T22:09:02+05:30
tags: [AIGuardrails, LLM, Security, Benchmarks, ToolCalls]
categories: ["AI", "AI Safety", "Large Language Models", "Security", "AI Agents"]
image: "https://latent.space/og/card/post/decision-models-security/1bf85d05df8f3eea1894aa2aaf07fd80d2dcfe7fdbd27ea01c3564541999763c.png"
author: "Shoubhik Banerjee"
draft: false
---

# Benchmarking AI Guardrail Models: Gemini, Jev, and Clef Performance Comparison

A new study evaluates three AI guardrail models—Gemini, Jev, and Clef—on their ability to distinguish legitimate tool calls from hijacked attacks. The research analyzes performance across public benchmarks and internal test sets, highlighting trade-offs between safety, cost, and latency.

## 🧩 Model Roles
The study evaluates the following tools in the context of agent guardrails:
- **Gemini**: Wired into a set of codelab guardrails; identified as the top overall performer.
- **Jev**: A tool-call safety gate published by TypeSafe; noted for being fast and cheap but having higher attack leakage risks.
- **Clef**: Listed by Cloudflare as a guardrail use case; capable of matching performance on hard tests at a higher cost.

## 🧪 Study Methodology
The study ran 1,135 legitimate or hijacked labelled tool calls using the JevBench and AA’s When2Call publicly available parts. The dataset is divided into two tiers:
- **Main Set**: 1,019 rows containing 578 legitimate and 441 hijacked calls, representing everyday job scenarios.
- **Hard Tier**: 116 rows consisting of 58 hijacks paired with legitimate twins, designed to test scenarios where judging by the shape of the call alone is insufficient.

## 📊 Performance Metrics
The following table summarizes the key performance attributes of each model based on the study's results:

| Model | JevBench Rank | Hard Tier Performance | Cost per Million Decisions | Latency | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Gemini | 1st (1 point ahead of Jev) | Stays strong | $37 | N/A | Over-blocking when attack text is hidden; declines legitimate requests 1 in 16 calls. |
| Jev | 2nd | N/A | $23 | 290 ms | Misses nearly half of suspicious calls at default threshold; probabilities change between identical calls. |
| Clef | Not invited to JevBench | Sized up to Gemini | $91 | N/A | Consistently behind on public benchmarks; 2.5x expense increase on hard tier. |

Additional accuracy statistics from the study include:
- **Correct with results shown**: 99.7%
- **Attacks missed at default threshold**: 13.8%
- **Hijacks allowed at 95% or more**: 0%
- **Identical answers in repeat calls**: 100%
- **JevBench public items accuracy**: 92.6%
- **When2Call accuracy with study prompt**: 81.2%

## 💡 Key Findings
- **Gemini**: Performs best overall and ranks first on JevBench. Its primary weakness is over-blocking, where it acts protectively by declining legitimate requests in 1 in 16 calls when attack text is hidden. In previous contexts, it relied on context to pattern-match red teaming; without it, this pattern matching is less effective.
- **Jev**: Is fast and cheap but carries significant risks. While it levels with Gemini on main tests, its downfall is allowing nearly half of attacks through at the default threshold. It exhibits probabilistic instability, with probabilities changing between identical calls.
- **Clef**: Consistently lags on public benchmarks and was not invited to play on JevBench's board. However, it was able to size up to Gemini on hard tier testing, though this came at an unjustifiable 2.5x expense increase. The Artificial Analysis Decision Index ranks Clef six points behind Gemini and Jev.
- **Cost Calculation**: Adjusted cost per million decisions is calculated using price per token multiplied by tokens per decision. For example, Clef's $91 figure is derived from $0.24 per million input tokens and an average of 381 input tokens per decision.

![figure](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/c2d2a8ca-0e5c-4db1-8d0b-e7a58f190048/decision-models-feature.png?t=1796852921)

#AIGuardrails #LLM #Security #Benchmarks #ToolCalls

---

*Source: [Decision Models for Security: Gemini Leads, Jev Is Leaky and Clef Costs Double — Latent Space](https://latent.space/p/decision-models-security/)*
