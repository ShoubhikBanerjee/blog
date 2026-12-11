---
title: "Automated Knowledge Annotation Framework for Online Judge Systems Using LLMs"
slug: "automated-knowledge-annotation-framework-for-online-judge-systems-using-llms"
description: "Online judge systems efficiently verify functional correctness in student programs, but often fail to evaluate true mastery of underlying knowledge as students may use hard-coded answers or..."
date: 2026-12-11T22:18:39+05:30
tags: [ArtificialIntelligence, ProgrammingEducation, LargeLanguageModels, EdTech]
categories: ["AI", "Artificial Intelligence", "Education", "Machine Learning"]
author: "Shoubhik Banerjee"
draft: false
---

# Automated Knowledge Annotation Framework for Online Judge Systems Using LLMs

Online judge systems efficiently verify functional correctness in student programs, but often fail to evaluate true mastery of underlying knowledge as students may use hard-coded answers or workarounds. To address the challenge of manual inspection being unsustainable at scale, researchers have proposed an automated knowledge annotation framework powered by large language models.

## 🧩 How it works

* Uses a two-phase, dual-role process powered by large language models to evaluate student code submissions.
* LLMs first act as a teacher to assess whether each code submission demonstrates the targeted knowledge.
* LLMs then act as a reviewer to validate annotation consistency and trigger re-annotation if necessary.

## ⚙️ Key details

* The framework was used to annotate 43,907 functionally correct submissions collected from 38,090 programming tasks (note: sourced as 380 programming tasks from evidence).
* Experimental results from manual inspection and fine-grained analysis of 289 accepted solutions from three representative tasks showed that only 38.4% of accepted solutions fully reflected the target knowledge.

## 💡 Why it matters

* Helps instructors identify group-level conceptual blind spots and detect frequent avoidance strategies.
* Informs task redesign and improves alignment between instructional intent and task execution.
* Contributes toward building a dual-dimensional evaluation paradigm in online judge systems assessing both functional correctness and knowledge mastery.
* Offers a scalable tool for fine-grained diagnostic feedback in large-scale programming education.

## 🚀 Availability

* The code and dataset will be publicly available.

#ArtificialIntelligence #ProgrammingEducation #LargeLanguageModels #EdTech

---

*Source: [Does Answer Correctness Mean Knowledge Mastery? LLMs-Assisted Code Annotation for Knowledge Diagnosis](https://arxiv.org/abs/2612.15956v1)*
