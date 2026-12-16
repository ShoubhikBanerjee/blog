---
title: "Hebbian Updates Enable LLMs to Learn New Facts and Math at Inference"
slug: "hebbian-updates-enable-llms-to-learn-new-facts-and-math-at-inference"
description: "Recent research introduces the Hebbian Update, a method for inference-time training on Large Language Models (LLMs). This approach updates the MLP's incoming weights as activations are computed,..."
date: 2026-12-16T18:08:19+05:30
tags: [LLM, InferenceTimeTraining, HebbianLearning, MachineLearning, Qwen25]
categories: ["AI", "Machine Learning", "Natural Language Processing", "AI Research"]
author: "Shoubhik Banerjee"
draft: false
---

# Hebbian Updates Enable LLMs to Learn New Facts and Math at Inference

Recent research introduces the Hebbian Update, a method for inference-time training on Large Language Models (LLMs). This approach updates the MLP's incoming weights as activations are computed, learning by strengthening associations between concepts in the text rather than through prediction error. The work investigates the extent of new capabilities LLMs can acquire through this process, running three experiments on Qwen2.5-1.5B.

## 🔍 Overview
The study demonstrates that LLMs are capable of learning complex, generalized concepts using inference-time associative updates. The experiments extend prior work by showing that associative updates can support learning beyond basic factual recall, achieving performance comparable to AdamW at substantially lower update costs. Recent in-place inference-time training methods have already demonstrated improved long-context reading comprehension and basic fact recall; this work probes the limits of that capability.

## 🧩 How it works
The Hebbian Update operates by updating weights immediately after activations are computed. Instead of minimizing prediction error, the model strengthens associations between concepts present in the text.
*   **Associative Updates:** The model performs associative updates as it reads input text.
*   **Inference-Time:** The training occurs during the inference phase, not during a separate pre-training cycle.
*   **Cost Efficiency:** The method achieves results with substantially lower update costs compared to standard optimizers like AdamW.

## ⚙️ Key details
Three specific experiments were conducted on the Qwen2.5-1.5B model to test these capabilities:

| Experiment | Test Scenario | Baseline Performance | Updated Model Performance |
| :--- | :--- | :--- | :--- |
| Fact Recall | Invented 512 facts | 0% accuracy | 98.4% recalled (504 of 512 facts, storing 32 at a time) |
| Math Operators | New math operators across nine rule-symbol combinations | 3.0% accuracy on held-out expressions | 81.0% after rule-guided training (66.5% after training on solved examples) |
| Text Recall | Large bodies of text (stories) | 1.1% of tokens recalled | 100% of stories recited from titles |

## 💡 Why it matters
These findings indicate that LLMs can acquire new capabilities without traditional gradient-based optimization. The model successfully:
*   Recalled newly assigned facts that did not exist in its training data.
*   Learned new mathematical operators and applied them to held-out expressions.
*   Memorized large bodies of text through associative learning alone.

#LLM #InferenceTimeTraining #HebbianLearning #MachineLearning #Qwen2.5

---

*Source: [How Far Can Associative Learning Take a Pretrained Language Model?](https://arxiv.org/abs/2612.23547v1)*
