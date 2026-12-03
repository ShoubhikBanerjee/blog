---
title: "RLEF uses conversion data to train LLM generators for recommendation systems"
slug: "rlef-uses-conversion-data-to-train-llm-generators-for-recommendation-systems"
description: "Industrial recommendation systems increasingly use large language model (LLM)-generated content as input. However, these generators are traditionally trained using language-level objectives that..."
date: 2026-12-03T12:14:01+05:30
tags: [RecommendationSystems, LLM, ReinforcementLearning, MobileAds, GenerativeAI]
categories: ["AI", "Machine Learning", "Generative AI", "Advertising"]
author: "Shoubhik Banerjee"
draft: false
---

# RLEF uses conversion data to train LLM generators for recommendation systems

### 📄 Context

Industrial recommendation systems increasingly use large language model (LLM)-generated content as input. However, these generators are traditionally trained using language-level objectives that ignore the specific retrieval outcomes their generated content induces. While attributed conversions appear to provide the missing supervision signal, each conversion reflects a specific interaction, resulting in sparse signals that do not generalize well across the broader candidate set.

### 🧩 How it works

The development proposes Reinforcement Learning from Ecosystem Feedback (RLEF), which combines attributed conversions with qualified off-loop engagement to create a rank-based reward over the serving candidate index. For mobile app advertising on a major platform, the method post-trains an LLM generator using on-policy rollouts scored by a frozen production encoder and serving-time candidate index. The system rewards profiles that rank feedback targets ahead of hard-negative competitors.

### ⚙️ Key details

*   **Performance Improvement:** Across five independent offline runs, RLEF improves recall@200 by 10.6% over a strong reward-filtered distillation baseline.
*   **Transferability:** Evaluations with nine dense encoders show that the approach transfers beyond the training embedding space.
*   **Source of Gain:** Reward-source controls indicate that ecosystem feedback supplies most of the performance gain.

### 🚀 Deployment Results

The system was deployed in two stages, showing the following impacts on App Ads metrics:

| Launch Stage | Generator Type | Topline Metric Lift | Conversion Rate Lift |
| :--- | :--- | :--- | :--- |
| First Launch | Zero-shot semantic-profile path | 2.1% | 1.0% |
| Follow-up | RLEF-trained with updated candidate ordering | 2.79% | 0.8% |

### 💡 Why it matters

This approach addresses the limitation of sparse conversion signals by leveraging broader ecosystem feedback. By aligning LLM training objectives with retrieval outcomes rather than just language-level goals, the method enables more effective content generation for industrial recommendation systems.

#RecommendationSystems #LLM #ReinforcementLearning #MobileAds #GenerativeAI

---

*Source: [RLEF: Reinforcement Learning from Ecosystem Feedback for LLM-Powered Industrial Retrieval](https://arxiv.org/abs/2612.03359v1)*
