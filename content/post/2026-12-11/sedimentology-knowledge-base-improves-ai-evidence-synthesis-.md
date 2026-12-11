---
title: "Sedimentology knowledge base improves AI evidence synthesis accuracy"
slug: "sedimentology-knowledge-base-improves-ai-evidence-synthesis-accuracy"
description: "A new knowledge base for sedimentology and stratigraphy has been constructed to address the issue of factual errors in AI-generated literature reviews. By integrating entity-level data with a..."
date: 2026-12-11T18:15:43+05:30
tags: [AI, Sedimentology, KnowledgeBase, LLMs, ScientificResearch]
categories: ["AI", "Natural Language Processing", "Knowledge Graphs", "Earth Sciences", "AI Evaluation"]
author: "Shoubhik Banerjee"
draft: false
---

# Sedimentology knowledge base improves AI evidence synthesis accuracy

## 🔍 Overview
A new knowledge base for sedimentology and stratigraphy has been constructed to address the issue of factual errors in AI-generated literature reviews. By integrating entity-level data with a structured argument layer, the system improves the accuracy of answers to cross-paper questions. The work demonstrates that providing specific evidence to a large language model significantly reduces hallucination rates in scientific synthesis.

## 🧩 How it works
The system addresses the limitation of general-purpose language models, which often invent or misattribute evidence when answering questions about sedimentological interpretations. To solve this, a knowledge base was built from 47 documents, storing both entity-level knowledge and an argument layer. This structure allows the model to retrieve specific claims and evidence spans rather than just text passages.

## ⚙️ Key details
The knowledge base and evaluation results include the following components and metrics:

- **Knowledge Base Scale**: Contains 15,961 entities, 24,765 relations, and 1,470 Toulmin-style claims.
- **Evidence Spans**: Includes 2,144 evidence spans, with 97.5% matched verbatim to the source text.
- **Stance Judgements**: Records 1,805 cross-paper stance judgements, comprising 292 supporting and 44 contradictory stances.
- **Evaluation Method**: Six retrieval conditions were tested on 40 cross-paper questions using a locally served 27B model.
- **Scoring**: Answers were scored blind by an independent LLM judge with a re-rating correlation of r = 0.94.

| Condition / Metric | Result |
| :--- | :--- |
| Closed-book answers | Contain at least one factual error in 75% of cases |
| Base score (text chunks) | 7.00 / 15 |
| Score with graph | 7.90 / 15 |
| Score with claim layer | 8.75 / 15 (error rate halved to 35%) |
| Oracle score | 12.85 / 15 |

The remaining gap between the best retrieval condition and the oracle score suggests that the limitation is primarily in evidence recall rather than reasoning capability.

## 🚀 Availability
The developers have released the code, the prompts, and the derived claim records for use and inspection.

#AI #Sedimentology #KnowledgeBase #LLMs #ScientificResearch

---

*Source: [A novel Toulmin knowledge graph framework for addressing ill-posed problems in geology: controlled experimental evaluation](https://arxiv.org/abs/2612.16149v1)*
