---
title: "Adaptive RAG Pipeline Outperforms Fixed Strategies in Web-to-Table Filling"
slug: "adaptive-rag-pipeline-outperforms-fixed-strategies-in-web-to-table-filling"
description: "Researchers released Web-to-Table, an evaluation framework and benchmark for filling data tables using retrieval-augmented generation (RAG) from live web pages. The study compares three RAG pipelines..."
date: 2026-12-03T12:14:01+05:30
tags: [RAG, WebSearch, Benchmarks, DataTables, LLM]
categories: ["AI", "Information Retrieval", "Generative AI", "Benchmarking", "Data Engineering"]
author: "Shoubhik Banerjee"
draft: false
---

# Adaptive RAG Pipeline Outperforms Fixed Strategies in Web-to-Table Filling

Researchers released Web-to-Table, an evaluation framework and benchmark for filling data tables using retrieval-augmented generation (RAG) from live web pages. The study compares three RAG pipelines to determine how retrieval for table-cell filling is best organized when values are spread across web pages with differing formats, recency, and reliability.

## 🔍 Overview
Tables that describe entities by their attributes are a common way to collect and compare information, but the values needed to fill such tables are often spread over web pages that differ in format, recency, and reliability. While RAG can fill table cells from the live web and link every value to the evidence that supports it, the optimal organization for retrieval in this task remained unclear prior to this comparison.

## 🧩 How it works
The Web-to-Table framework allows three RAG pipelines to share entity matching, evidence-only extraction, and deterministic data fusion. They differ mainly in their retrieval strategies:

*   **Value-wise pipeline:** Searches once per cell.
*   **Record-wise pipeline:** Searches once per entity.
*   **Adaptive RAG pipeline:** Performs additional searches with queries written by the language model wherever evidence remains insufficient.

## ⚙️ Key details
The study utilized W2T-Bench, a new benchmark consisting of 1,200 cells on products, cities, and athletes featuring multi-hop attributes, with reference sources excluded. The results indicated that the adaptive RAG pipeline was the most accurate on every dataset across three rounds.

| Metric | Adaptive RAG | Value-wise | Record-wise |
| :--- | :--- | :--- | :--- |
| Cell Accuracy | 89.9% | 85.1% | 70.4% |
| Search Efficiency | 41% fewer searches than value-wise | Baseline | N/A |
| Cost | ~26% lower than value-wise | Baseline | N/A |

All pipelines achieved approximately 95% precision on filled cells, meaning the primary difference between them was how many cells they could successfully fill.

## 💡 Why it matters
The findings suggest that adaptive retrieval strategies, which trigger additional searches when evidence is insufficient, can significantly improve the accuracy of filling data tables from the web while simultaneously reducing the number of searches and associated costs compared to fixed value-wise or record-wise approaches.

#RAG #WebSearch #Benchmarks #DataTables #LLM

---

*Source: [Web-to-Table: A Comparison of RAG Pipelines for Web-based Table Completion](https://arxiv.org/abs/2612.03623v1)*
