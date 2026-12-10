---
title: "FineSum: 8B LLM for Enterprise Support Summarization and RAG Testing"
slug: "finesum-8b-llm-for-enterprise-support-summarization-and-rag-testing"
description: "FineSum is a compact 8B-parameter large language model trained via distillation from a LLaMA-3.3-70B-Instruct teacher. The development introduces a specific workflow for enterprise support that..."
date: 2026-12-10T22:09:02+05:30
tags: [FineSum, LLM, RAG, Distillation, EnterpriseAI]
categories: ["AI", "Natural Language Processing", "Retrieval-Augmented Generation", "Model Optimization", "Enterprise Software"]
author: "Shoubhik Banerjee"
draft: false
---

# FineSum: 8B LLM for Enterprise Support Summarization and RAG Testing

FineSum is a compact 8B-parameter large language model trained via distillation from a LLaMA-3.3-70B-Instruct teacher. The development introduces a specific workflow for enterprise support that combines this distilled model with a retesting procedure for retrieval-augmented generation (RAG) systems to manage document updates efficiently.

## 🧩 How it works

*   **Distillation Method**: FineSum is trained using teacher-generated one-sentence summaries, requiring no human-written training summaries.
*   **Output Constraints**: The model targets a strict output contract where every summary is constrained to a single sentence, must preserve exact error codes and component identifiers, and is PII-free.
*   **RAG Retesting**: A retesting procedure rebuilds post-update requests for RAG systems. It reuses the previous output when the full request matches and scores every output against its current reference.
*   **Determinism**: For a deterministic decoder, this retesting procedure reproduces the outputs and regression decisions of a full rerun.

## ⚙️ Key details

*   **Factuality**: Under FineSurE evaluation, FineSum closely matches the teacher's factuality while substantially improving conciseness over instruction-tuned 8B baselines.
*   **Safety and Recall**: In a 300-case evaluation across 15 issue categories, domain experts observed no PII in the outputs and measured 96.1% entity recall.
*   **Retrieval Impact**: In a real enterprise case-to-KB retrieval task, augmenting raw case descriptions with FineSum summaries improves Recall@3 by up to 3.5 points on BM25 (p < 0.001). This benefit was specific to lexical retrieval; gains on the dense NV-Embed retriever were small and not statistically significant.
*   **Cost Savings**: A replay of six Go, pandas, and CPython release transitions saved 81 of 172 post-update generations (47.1%) and recovered all 11 archived regressions.
*   **Eligibility Rates**: A fresh evaluation on 64 HoH questions found 12 exact matches among 128 four-passage requests (9.4%). Reducing the context to one passage raised eligibility to 66 of 128 requests, though this change lowered Qwen accuracy by 7.81 percentage points and raised SmolLM2 accuracy by 25.00 points.

| Component | Function/Result |
| :--- | :--- |
| FineSum | 8B LLM distilled from LLaMA-3.3-70B-Instruct for single-sentence, PII-free summaries |
| RAG Retesting | Reuses outputs when full request matches to reduce generation cost during document updates |
| BM25 Retrieval | Recall@3 improved by up to 3.5 points with FineSum augmentation |
| Go/pandas/CPython Replay | Saved 47.1% of post-update generations |

## 💡 Why it matters

These results support the use of teacher-supervised adaptation of compact LLMs as a practical and deployment-efficient normalization step for enterprise support workflows. The retesting procedure allows exact reuse to reduce the generation cost of a full retest, with savings that depend on the specific workload and retrieval configuration.

#FineSum #LLM #RAG #Distillation #EnterpriseAI

---

*Source: [FineSum: Compact LLM Adaptation for Enterprise Issue Summarization and KB Retrieval](https://arxiv.org/abs/2612.13750v1)*
*Source: [Exact Request Reuse for Regression Testing in Retrieval-Augmented Generation](https://arxiv.org/abs/2612.14597v1)*
