---
title: "FINCH 2.0 Benchmark Tests Financial Multi-Turn Text-to-SQL"
slug: "finch-2-0-benchmark-tests-financial-multi-turn-text-to-sql"
description: "A new evaluation framework called FINCH 2.0 has been released to address gaps in how large language models handle multi-turn, ambiguous, and analytically complex text-to-SQL tasks in the financial..."
date: 2026-12-10T22:09:02+05:30
tags: [LLM, TexttoSQL, Finance, Benchmark, Evaluation]
categories: ["AI", "Natural Language Processing", "Database Technology", "Financial Technology", "Model Evaluation"]
author: "Shoubhik Banerjee"
draft: false
---

# FINCH 2.0 Benchmark Tests Financial Multi-Turn Text-to-SQL

A new evaluation framework called FINCH 2.0 has been released to address gaps in how large language models handle multi-turn, ambiguous, and analytically complex text-to-SQL tasks in the financial sector.

## 🔍 Overview
Large language models perform well on single-turn text-to-SQL tasks but degrade when faced with multi-turn, ambiguous, or analytically complex questions. Existing benchmarks typically test these capabilities separately and none combine a per-turn decision to answer, ask for clarification, or refuse with compound queries and adversarial variants of the same turns. This new development addresses this specific gap within the finance domain.

## 🧩 How it works
The benchmark utilizes a seeded planner that fixes each conversation's structure over 43 protocols in six series before an LLM writes any text. This approach yields FINCH 2.0, which includes 16 databases across 7 financial verticals. The dataset consists of 469 tables and 3,674 columns. It features 13,024 conversations and 176,860 turns, of which 158,118 are answerable question-SQL pairs. Automated checks validate every turn, and seven domain experts rated 86.0% of 1,287 sampled turns fully correct, with a 95.7% accuracy rate in the test split.

## ⚙️ Key details
Evaluation on a 2,400-conversation test split reveals the following performance characteristics:
- Three open-weight models refuse unanswerable questions reliably, with recall ranging from 89.5% to 95.3%.
- These models ask for clarification on only 34.9% to 57.7% of turns that need it.
- All evaluated models fall below the 94.0% Action Accuracy threshold of always answering.
- On turns where a text-only classifier misjudges, ASK recall drops to 20.1%–48.8%.
- SQL quality scores fall from 0.53–0.57 on easy queries to 0.28–0.33 on hard ones.

#LLM #Text-to-SQL #Finance #Benchmark #Evaluation

---

*Source: [FINCH 2.0: Knowing When Not to Answer in Conversational Financial Text-to-SQL](https://arxiv.org/abs/2612.14463v1)*
