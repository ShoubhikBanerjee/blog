---
title: "DRC-KG: Bilingual Dataset for Dengue Transmission Evidence"
slug: "drc-kg-bilingual-dataset-for-dengue-transmission-evidence"
description: "Researchers have introduced DRC-KG, a bilingual, evidence-traceable dataset designed to address the fragmentation of epidemiological, laboratory, and vector surveillance evidence in infectious..."
date: 2026-12-17T18:15:59+05:30
tags: [DRCKG, KnowledgeGraph, Epidemiology, Dengue, Ontology]
categories: ["AI", "Biomedical NLP", "Knowledge Graphs", "Public Health", "Data Science"]
author: "Shoubhik Banerjee"
draft: false
---

# DRC-KG: Bilingual Dataset for Dengue Transmission Evidence

Researchers have introduced DRC-KG, a bilingual, evidence-traceable dataset designed to address the fragmentation of epidemiological, laboratory, and vector surveillance evidence in infectious disease transmission assessments. The resource is built specifically from dengue research-case articles to model case-level evidence and transmission uncertainties within a structured knowledge graph framework.

## 🧩 How it works
DRC-KG uses research cases as the organizing unit, annotating knowledge units extracted from narrative text and 348 tables. These annotations are mapped to a domain ontology aligned with BFO, GeoSPARQL, and IDO/IDODEN. The system explicitly models transmission relations as identifiable instances that retain reported source-target associations, supporting evidence, and certainty qualifiers from the original studies. This approach distinguishes inferred associations from confirmed pathways, ensuring that case-level evidence, transmission assessments, and their uncertainties are represented together.

## ⚙️ Key details
- **Source Data:** 261 dengue research-case articles (138 from CNKI in Chinese, 123 from Web of Science in English).
- **Scale:** Contains 213,851 annotation records and 5,082,372 RDF triples.
- **Coverage:** Covers 45 countries and regions spanning the period from 1963 to 2025.
- **Language:** Bilingual dataset supporting both Chinese and English.

| Metric | Value |
| :--- | :--- |
| Fact Recall | 93.91% |
| Fact-level Precision | 90.16% |
| Cohen's Kappa | 0.823 |
| Cross-language Mapping Accuracy | 96.17% |
| Competency-Question Pass Rate (Evidence-aware) | 92.5% |
| Competency-Question Pass Rate (Simplified SPO) | 40.0% |

## 💡 Why it matters
Existing knowledge graphs rarely represent case-level evidence and transmission uncertainties together. By enabling evidence-aware retrieval and cross-case comparison, DRC-KG allows for a more robust analysis of dengue transmission. Validation tests indicate that using the evidence-aware representation significantly outperforms simplified SPO triples in competency-question tests, supporting the dataset's utility in distinguishing between confirmed pathways and inferred associations in complex epidemiological contexts.

#DRC-KG #KnowledgeGraph #Epidemiology #Dengue #Ontology

---

*Source: [An evidence-traceable knowledge graph of dengue research cases](https://arxiv.org/abs/2612.25748v1)*
