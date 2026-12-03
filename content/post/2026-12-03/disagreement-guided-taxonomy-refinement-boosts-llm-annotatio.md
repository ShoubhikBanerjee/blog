---
title: "Disagreement‑Guided Taxonomy Refinement Boosts LLM Annotation Agreement"
slug: "disagreementguided-taxonomy-refinement-boosts-llm-annotation-agreement"
description: "A new expert‑led approach called Disagreement‑Guided Taxonomy Refinement (DGTR) uses recurring disagreements among multiple large language models as evidence to iteratively improve a linguistic error..."
date: 2026-12-03T18:10:09+05:30
tags: [LLM, Taxonomy, AIResearch, NLP]
categories: ["AI", "Natural Language Processing", "Machine Learning", "Artificial Intelligence"]
author: "Shoubhik Banerjee"
draft: false
---

# Disagreement‑Guided Taxonomy Refinement Boosts LLM Annotation Agreement

A new expert‑led approach called Disagreement‑Guided Taxonomy Refinement (DGTR) uses recurring disagreements among multiple large language models as evidence to iteratively improve a linguistic error taxonomy.

## 🔍 Overview
- DGTR treats recurrent LLM disagreement as diagnostic evidence for taxonomy revision.
- Experts record the expected effect of each revision before re‑annotation.

## 🧩 How it works
- Multiple LLMs independently annotate the same dataset.
- Recurrent disagreements are identified and diagnosed.
- Experts revise the taxonomy based on these diagnoses and log expected impacts.
- The revised taxonomy is applied to a new round of annotation.

## ⚙️ Case study details
- Controlled retrospective case study.
- Five LLMs labeled the same learner edits.
- Three existing versions of a Chinese learner grammatical error taxonomy were used.

## 📈 Results
- Fleiss' κ agreement rose from 0.52 to 0.72 on the development set.
- The improvement was replicated on the test set.
- Blind check: two experts agreed on major label layers, and model labels largely matched their consensus.

## 💡 Why it matters
- Demonstrates that LLM disagreement can provide scalable, systematic evidence for taxonomy development.
- Allows experts to decide which distinctions are worth keeping.

#LLM #Taxonomy #AIResearch #NLP

---

*Source: [LLMs Probe, Experts Decide: Disagreement-Guided Taxonomy Refinement](https://arxiv.org/abs/2612.02935v1)*
