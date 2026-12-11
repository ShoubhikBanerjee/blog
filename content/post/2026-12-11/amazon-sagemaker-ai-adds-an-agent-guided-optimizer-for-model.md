---
title: "Amazon SageMaker AI adds an agent‑guided optimizer for model selection and deployment"
slug: "amazon-sagemaker-ai-adds-an-agentguided-optimizer-for-model-selection-and-deployment"
description: "Amazon SageMaker AI has introduced the SageMaker AI optimizer, an agent‑guided experience that helps machine learning engineers and data scientists find or build models that meet quality, latency,..."
date: 2026-12-11T18:15:43+05:30
tags: [AmazonSageMaker, AIOptimizer, MachineLearning, DataScience, ModelSelection]
categories: ["AI", "Machine Learning", "AI Agents", "Data Science", "Model Development"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/09/ML-22441-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon SageMaker AI adds an agent‑guided optimizer for model selection and deployment

Amazon SageMaker AI has introduced the SageMaker AI optimizer, an agent‑guided experience that helps machine learning engineers and data scientists find or build models that meet quality, latency, and cost criteria.

## 🔍 Overview
- The optimizer turns a use case into evaluation criteria.
- It connects data preparation, evaluation, model customization, deployment, and monitoring in one workflow.
- The service is available in Amazon SageMaker Studio or via coding agents such as Claude, Codex, or Kiro.

## 🧩 How it Works
- An AI agent proposes a plan and runs the heavy work as managed background jobs.
- Before any step that spends money or changes data, the agent shows the intended action and cost, awaiting approval, edit, or redirect.

## 🚀 Use Case Example
- A marketplace catalog team wants to turn noisy bicycle‑component listings from thousands of independent sellers into 16 structured attributes (e.g., component type, brand, speed count, tire width, material).
- For each attribute, the model returns:
  * Extracted: the text exactly as written in the listing.
  * Normalized: a standard value (e.g., “2.4in” → 61 mm).
- The team’s goal is to fine‑tune a small Qwen model for this narrow extraction and normalization task.

## ⚙️ Development Process
- The scope covers five subcategories (drivetrain, brakes, wheels & tires, cockpit, pedals) for English listings in mixed imperial and metric units.
- The agent pauses after task 6 for approval.
- After approval, it creates a SageMaker AI project before generating any record.
- Every dataset version, quality report, and review decision is logged for traceability.
- Candidate models are benchmarked on a generated evaluation set; the best trade‑off between accuracy, cost, latency, and throughput is selected.

## 📊 Dataset Creation
- Three datasets are planned: training, validation, and a gold test set that remains frozen until final evaluation.
- Training and validation data: about 1,100 records generated; after dropping ~100 duplicates or low‑confidence records, 900 training and 100 validation records remain.
- Gold set: 450 records generated with a separate seed; the best 400 are kept, 80 per subcategory.

## 🗂️ Output Format
- Each record contains 16 keys.
- The completion holds two objects with the same keys: **extracted** (as written) and **normalized** (standard form).
- Labels come from the Claude Haiku 5.5 model grounded in web sources and include a confidence score, enabling flagging or filtering of low‑confidence records.

## 📌 Availability
- The optimizer can be accessed directly within SageMaker Studio or through coding agents.


![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/09/ML-22441-1-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/09/ML-22441-2-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/09/ML-22441-3-1.png)

#AmazonSageMaker #AIOptimizer #MachineLearning #DataScience #ModelSelection

---

*Source: [Accelerate data preparation with the Amazon SageMaker AI optimizer | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/accelerate-data-preparation-with-the-amazon-sagemaker-ai-optimizer/)*
