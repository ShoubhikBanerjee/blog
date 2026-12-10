---
title: "AI2 and Google Cloud Release Next-Gen Olmo Mixture‑of‑Experts Model"
slug: "ai2-and-google-cloud-release-next-gen-olmo-mixtureofexperts-model"
description: "AI2 and Google Cloud have released the next version of the Olmo mixture‑of‑experts model, trained on 14 trillion tokens across 3,072 Cloud TPU v4 chips in under 18 days."
date: 2026-12-10T22:09:02+05:30
tags: [AI, OpenModels, TPU, MixtureOfExperts, AIResearch]
categories: ["AI", "Machine Learning", "AI Research", "Natural Language Processing"]
image: "https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/Wk_3rI123oP2lzt2RJjVt.png"
author: "Shoubhik Banerjee"
draft: false
---

# AI2 and Google Cloud Release Next-Gen Olmo Mixture‑of‑Experts Model

AI2 and Google Cloud have released the next version of the Olmo mixture‑of‑experts model, trained on 14 trillion tokens across 3,072 Cloud TPU v4 chips in under 18 days.

## 🔍 Overview
- Partnership explores model architecture, training methodology, and large‑scale AI infrastructure to enable more capable and efficient open models.
- Earlier research with Google Cloud reproduced Olmo‑3 7B pretraining and mid‑training using MaxText and Cloud TPUs, matching evaluation results from original PyTorch runs.
- The next version builds on that groundwork.

## 🧩 How it Works
- Mixture‑of‑experts architecture with 72.6 B total parameters and 4.1 B active per token.
- Each token routes to 8 of 256 experts plus a shared expert.
- Every eighth layer uses full attention; others use Kimi Delta Attention.
- EMO training groups experts for domains such as math and code.
- Updated routing strategy selects experts only from text seen so far, improving early‑token performance.

## ⚙️ Key Details
- Pretrained on 14 trillion tokens in 17.8 days with a single slice of 3,072 Cloud TPU v4 chips.
- Training stack: JAX, MaxText, Cloud Pathways (single-controller across 768 hosts), Pallas custom kernels, and GKE.
- 422 wall‑clock hours: 96.3% training, 1.7% checkpointing/evaluation, 2.0% recovery.
- Peak MFU rose from 12% in early October to ~30% on the hero run.
- In preliminary evaluations, performs on par with or better than Olmo‑3 32B while using roughly 70% less compute.

## 💡 Why it Matters
- Openness: every Olmo release includes weights, training data, and code, enabling researchers to find and fix hidden problems.
- The collaboration demonstrates hardware‑model co‑design and portability of the training recipe across frameworks.
- The project democratizes understanding of how language models are built and encourages community innovation.

![figure](https://www.datocms-assets.com/64837/1796841942-ai2-olmo-tpus-neurips-featured-image-development-v7.png)

#AI #OpenModels #TPU #MixtureOfExperts #AIResearch

---

*Source: [Training the next Olmo with Google Cloud TPUs](https://huggingface.co/blog/allenai/google-cloud-neurips)*
