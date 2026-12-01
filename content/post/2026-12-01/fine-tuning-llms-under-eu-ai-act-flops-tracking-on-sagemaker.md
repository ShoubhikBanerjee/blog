---
title: "Fine‑Tuning LLMs Under EU AI Act: FLOPs Tracking on SageMaker"
slug: "finetuning-llms-under-eu-ai-act-flops-tracking-on-sagemaker"
description: "Under the EU AI Act, fine‑tuning large language models (LLMs) can change an organization’s legal status, and Amazon’s Fine‑Tuning FLOPs Meter now makes it easier to measure the required compute on..."
date: 2026-12-01T12:07:23+05:30
tags: [EUAIACT, LLM, FineTuning, SageMaker, FLOPs, Compliance]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Regulation", "Cloud Computing"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/05/12/ml-20303.png"
author: "Shoubhik Banerjee"
draft: false
---

# Fine‑Tuning LLMs Under EU AI Act: FLOPs Tracking on SageMaker

Under the EU AI Act, fine‑tuning large language models (LLMs) can change an organization’s legal status, and Amazon’s Fine‑Tuning FLOPs Meter now makes it easier to measure the required compute on SageMaker.  

## 🔍 Overview
- EU AI Act obligations for GPAI models began on 2 Aug 2025.
- Enforcement, including fines, starts on 2 Aug 2026.
- Models released before 2 Aug 2025 must comply by 2 Aug 2027.
- Fines for operators are tiered: up to €35 M or 7 % turnover for prohibited practices; up to €15 M or 3 % for other obligations; up to €7.5 M or 1 % for incorrect info.
- Providers of GPAI models face fines up to €15 M or 3 % turnover.

## 🧩 How It Works
- Amazon SageMaker AI offers managed ML services for building, training, and deploying models.
- SageMaker Training jobs handle provisioning, scaling, cluster management, and automatic de‑commissioning.
- Built‑in governance via AWS CloudTrail and Amazon CloudWatch.
- Fine‑Tuning FLOPs Meter adds compliance tracking and integrates into existing SageMaker AI pipelines.
- A single configuration flag captures FLOPs during a fine‑tuning job.

## ⚙️ Key Details
| Pretraining Compute | Threshold | Condition |
|---|---|---|
| ≥ 10²⁵ FLOPs | 3.3×10²⁴ FLOPs | Systemic Risk Threshold |
| ≥ 10²³ FLOPs | 30 % of pretraining compute | Relative Threshold |
| < 10²³ FLOPs | 3.3×10²² FLOPs | Default Threshold |

The Fine‑Tuning FLOPs Meter automatically selects the appropriate scenario based on the presence of the PRETRAIN_FLOPS environment variable. For example, fine‑tuning Llama‑3‑70B (pretrained with ≈ 1.5×10²⁴ FLOPs) sets a threshold of 4.5×10²³ FLOPs; exceeding this indicates potential provider status.

## 🚀 Availability
- The Fine‑Tuning FLOPs Meter toolkit is open‑source.
- It can be integrated into existing SageMaker AI pipelines.

## 💡 Why It Matters
- Exceeding the computed thresholds signals that an organization may be considered a provider of the modified model under EU obligations.
- Compliance can be demonstrated through the voluntary General‑Purpose AI Code of Practice.
- Accurate FLOPs tracking helps avoid regulatory fines and ensures alignment with the EU AI Act.

#EUAIACT #LLM #FineTuning #SageMaker #FLOPs #Compliance

---

*Source: [Navigating EU AI Act requirements for LLM fine-tuning on Amazon SageMaker AI | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/navigating-eu-ai-act-requirements-for-llm-fine-tuning-on-amazon-sagemaker-ai/)*
