---
title: "New AI models expand RNA analysis capabilities"
slug: "new-ai-models-expand-rna-analysis-capabilities"
description: "The CodonFM family of open RNA foundation models is expanding with two new 5-billion-parameter models to help researchers tackle this challenge and analyze genetic variants."
date: 2026-12-03T06:10:54+05:30
tags: [RNAAnalysis, AIModels, Genomics, ProteinExpression, TherapeuticRNA]
categories: ["AI", "Artificial Intelligence", "Biotechnology", "Genomics", "Machine Learning"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/codonfm-5b-featured-660x370.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# New AI models expand RNA analysis capabilities

The CodonFM family of open RNA foundation models is expanding with two new 5-billion-parameter models to help researchers tackle this challenge and analyze genetic variants.

## 🔍 Overview
- CodonFM-5B and CodonFM-5B-CDWT are new models supporting variant effect prediction and codon optimization.
- Both are available under the same open license as existing CodonFM checkpoints.

## 🧩 How it works
- CodonFM learns context-dependent codon usage patterns in protein-coding sequences.
- By tokenizing individual codons rather than amino acids, it preserves synonymous sequence variation.
- Codon optimization modifies nucleotide sequences to increase protein expression without changing the encoded amino acid sequence.
- CodonFM scores candidate sequences for laboratory testing in therapeutic and vaccine RNA design.

## ⚙️ Key details
- RNA design involves a vast search space, making evaluation of millions of designs prohibitively expensive.
- Arc Institute, Ansa Bio, and NVIDIA used CodonFM to optimize sequences encoding GFP and luciferase.
- CodonFM-guided designs increased protein expression relative to wild-type sequences by nearly 4x for GFP and 2x for luciferase.
- CodonFM 5B is available with two pretraining methods: random codon masking and codon-weighted masking.
- As model size increases, validation loss decreases, indicating better predictions on held-out sequences.
- The larger models further reduce codon confusion compared with smaller models.
- Synonymous DNA variants do not alter the encoded amino acid sequence but can contribute to disease.
- Models that use only amino acid sequences cannot distinguish these variants.
- On the evaluated ClinVar dataset, the two 5B EnCodon models outperform smaller CodonFM models and other evaluated methods.
- The team evaluated CodonFM on 1,471 curated cancer-observed synonymous variants.
- After controlling for GC content, trinucleotide context, and gene identity, the 5B models outperformed other evaluated algorithms and models.

## 🚀 Availability
- Both models are available under the same open license as the existing CodonFM checkpoints.

## 💡 Why it matters
- These results support further evaluation of CodonFM for mRNA design.


![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/figure-2-12.webp)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/figure-4-5.webp)

#RNAAnalysis #AIModels #Genomics #ProteinExpression #TherapeuticRNA

---

*Source: [Boost Protein Expression and Predict Variant Effects with CodonFM 5B | NVIDIA Technical Blog](https://developer.nvidia.com/blog/boost-protein-expression-and-predict-variant-effects-with-codonfm-5b/)*
