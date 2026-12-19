---
title: "Amazon SageMaker AI adds numeric performance targets for inference"
slug: "amazon-sagemaker-ai-adds-numeric-performance-targets-for-inference"
description: "Amazon SageMaker AI inference recommendations can now include numeric performance targets. The system benchmarks candidate configurations on real GPU instances and returns deployment-ready..."
date: 2026-12-19T06:09:00+05:30
tags: [AmazonSageMaker, AIInference, GPUBenchmarking, AWS, ModelDeployment]
categories: ["AI", "Machine Learning", "Cloud Computing", "AI Infrastructure"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/17/ML-22415-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon SageMaker AI adds numeric performance targets for inference

Amazon SageMaker AI inference recommendations can now include numeric performance targets. The system benchmarks candidate configurations on real GPU instances and returns deployment-ready recommendations with measured performance.

## 🔍 Overview
- Announces numeric performance targets for SageMaker AI inference recommendations.
- For each configuration, the system reports the measured value, whether the target was MET or NOT_MET, and an estimated cost.
- Benchmarks run on real instances and incur standard SageMaker AI charges, with no additional charge for numeric targets.

## 🧩 How it works
- A recommendation job accepts a model, a workload configuration describing traffic and load, one target, and up to three instance types.
- A configuration consists of an instance type plus a tensor-parallel layout, which defines how many GPUs one model copy uses.
- Latency targets are judged on one model copy.
- Throughput and cost targets are judged on the whole deployment, projected from one measured copy times the number of copies.
- The job creates and removes benchmark endpoints, checks that enough requests completed, sizes the deployment to the load, and prices options from the AWS Price List.
- A measurement with more than 1 percent failed requests does not count as MET.

## ⚙️ Key details
| Target | Type | Metric | Stat | Example |
| :--- | :--- | :--- | :--- | :--- |
| TTFT (ms) | Ceiling | ttft-ms | p50 or p90 | p90 at most 300 ms |
| Request latency (ms) | Ceiling | request-latency-ms | p50 or p90 | p90 at most 8,500 ms |
| Requests per second | Floor | requests-per-second | None | At least 20 |
| Cost per million tokens | Ceiling | cost-per-million-tokens | None | At most $1.00 |

- An AWS Identity and Access Management (IAM) execution role with read access to the model in Amazon S3 and write access to the output location is required.
- Quota for endpoint usage on the compared instance types is a prerequisite; many GPU instance types, including ml.g7e.12xlarge, default to 0 for endpoint usage quotas.
- Cost-per-million-tokens is based on public On-Demand prices.

## 📊 Example
- A running example serves a mixture-of-experts (MoE) model with about 120 billion parameters in 8-bit floating point (FP8, about 120 GB).
- Figure 1 shows a model of about 120 billion parameters serving 48 concurrent requests with a service level objective (SLO) of 8.5 seconds at p90.
- Each latency job in this example ran for about 62 minutes on a single ml.g7e.12xlarge, about $11 at On-Demand prices.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/17/ML-22415-1-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/17/ML-22415-2-1.png)

#AmazonSageMaker #AIInference #GPUBenchmarking #AWS #ModelDeployment

---

*Source: [Set numeric targets in Amazon SageMaker AI inference recommendations | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/set-numeric-targets-in-amazon-sagemaker-ai-inference-recommendations/)*
