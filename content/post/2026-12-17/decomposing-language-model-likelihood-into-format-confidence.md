---
title: "Decomposing Language Model Likelihood into Format, Confidence, and Knowledge"
slug: "decomposing-language-model-likelihood-into-format-confidence-and-knowledge"
description: "Researchers have demonstrated a method to decompose the likelihood that language models assign to human responses into three distinct components: format expectations, confidence levels, and knowledge..."
date: 2026-12-17T22:13:15+05:30
tags: [LLMs, HumanBehaviour, Calibration, ModelInterpretability, CognitiveScience]
categories: ["AI", "Machine Learning", "Cognitive Modeling", "Model Interpretability", "NLP"]
author: "Shoubhik Banerjee"
draft: false
---

# Decomposing Language Model Likelihood into Format, Confidence, and Knowledge

Researchers have demonstrated a method to decompose the likelihood that language models assign to human responses into three distinct components: format expectations, confidence levels, and knowledge about the individual. This approach allows for a clearer understanding of how models predict human behaviour compared to expert cognitive models.

## 🧩 How it works

Models of human behaviour, including cognitive models and human-trained language models, are typically evaluated by the likelihood they assign to real human responses. The study introduces an exact decomposition with cross-validated calibration that separates three specific elements within this likelihood:

- **Format**: Whether the model expects a valid answer.
- **Confidence**: How sure the model is.
- **Knowledge**: What the model knows about the specific person.

The dominance of each component varies based on the amount of data available regarding the individual. For instance, on a first response from a person, format accounts for half of the likelihood. When provided with a long record of a person, a base model with no behavioural training predicts people better than the expert cognitive model in 28 of 33 domains, with the 70B parameter version winning in 30 domains.

## ⚙️ Key details

The study highlights specific effects of post-training on model behaviour:

- Post-training causes models to become over-confident about people rather than ignorant of them.
- Raw likelihood understates all six post-trained models scored in the study.
- For one specific chat model, wins over cognitive models increased from 8 to 21 following post-training.

On 188 unseen experiments, behavioural training primarily teaches the answer format. Beneath this, it establishes a prior regarding how strongly people repeat rewarded choices, which pretraining lacks. The performance of this prior varies by model type:

- **Open models (up to 70B)**: Explain 10–23% of the human effect.
- **Behaviour-trained models**: Explain 64–75% of the human effect.

## 🚀 Availability

The research team has released the code and protocol for this study.

#LLMs #HumanBehaviour #Calibration #ModelInterpretability #CognitiveScience

---

*Source: [What Is in a Likelihood? Format, Confidence and Knowledge in Models of Human Behaviour](https://arxiv.org/abs/2612.25787v1)*
