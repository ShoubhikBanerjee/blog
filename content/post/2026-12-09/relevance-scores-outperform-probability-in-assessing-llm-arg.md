---
title: "Relevance scores outperform probability in assessing LLM argument soundness"
slug: "relevance-scores-outperform-probability-in-assessing-llm-argument-soundness"
description: "Researchers have adapted a relevance measure from confirmation theory to evaluate large language models (LLMs), finding that relevance scores often distinguish sound arguments from unsound ones more..."
date: 2026-12-09T22:09:01+05:30
tags: [LLMs, MachineLearning, ConfirmationTheory, AIEvaluation, NaturalLanguageProcessing]
categories: ["AI", "Machine Learning", "Natural Language Processing", "AI Research", "Model Evaluation"]
author: "Shoubhik Banerjee"
draft: false
---

# Relevance scores outperform probability in assessing LLM argument soundness

Researchers have adapted a relevance measure from confirmation theory to evaluate large language models (LLMs), finding that relevance scores often distinguish sound arguments from unsound ones more effectively than raw probability outputs alone.

## 🔍 Overview
The study investigates whether a relevance score $R(Y, X)$ provides a better indicator of argument soundness than the probability $P(Y \mid X)$ that an LLM outputs a specific text $Y$ given input $X$. While users may interpret high probability as confidence in correctness, probability can remain high even when the input $X$ is not relevant to the truth of $Y$. Confirmation theory treats probability and relevance as two distinct dimensions of argument strength. The research addresses two primary questions: whether relevance scores distinguish sound from unsound arguments better than probability, and how much overlap and absorption exists between these two metrics.

## 🧩 How it works
The researchers utilized 27 instruction-tuned LLMs from six model families, with parameter counts ranging from 135 million to 72 billion. They tested these models using templated arguments built from the PopQA dataset. In this context, a "sound argument" is defined as one with a true completed sentence, such as $X$ = "The capital of France is" and $Y$ = "Paris".

## ⚙️ Key details
- Relevance distinguished sound from unsound arguments better than probability alone in 26 of the 27 LLMs tested.
- This difference was statistically significant in 22 of those 26 models after False Discovery Rate (FDR) correction.
- The performance gap between relevance and probability is largest in models with fewer than 2 billion parameters, where average precision is 0.78 for relevance and 0.67 for probability.
- For LLMs with more than 13 billion parameters, the gap between the two metrics averages 0.03.
- In LLMs with fewer than 2 billion parameters, probability captures approximately 23% of what relevance explains about argument soundness.
- In LLMs with more than 13 billion parameters, this figure rises to 50%, indicating greater overlap between probability and relevance scores as model size increases.
- There is no clear evidence that vocabulary size or the LLMs' width-to-depth ratio explains this additional overlap.

## 💡 Why it matters
The findings suggest that relying solely on LLM output probabilities may not provide a complete picture of a model's reasoning validity. For smaller models, relevance serves as a significantly stronger signal of soundness compared to probability. As model scale increases, probability and relevance become more aligned, but relevance remains a distinct and potentially useful dimension for evaluating argument quality.

#LLMs #MachineLearning #ConfirmationTheory #AIEvaluation #NaturalLanguageProcessing

---

*Source: [Argument Strength at Scale: Bayesian Relevance vs. Conditional Probability in Large Language Models](https://arxiv.org/abs/2612.12407v1)*
