---
title: "Amazon SageMaker AI adds Inference Recommendations for HyperPod on Amazon EKS"
slug: "amazon-sagemaker-ai-adds-inference-recommendations-for-hyperpod-on-amazon-eks"
description: "Amazon SageMaker AI now offers automated inference recommendations directly on HyperPod clusters managed by Amazon EKS, including optional model optimization."
date: 2026-12-31T22:07:16+05:30
tags: [SageMaker, HyperPod, InferenceOptimization]
categories: ["AI", "Machine Learning", "Cloud Computing", "MLOps"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/24/ML-22347-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon SageMaker AI adds Inference Recommendations for HyperPod on Amazon EKS

Amazon SageMaker AI now offers automated inference recommendations directly on HyperPod clusters managed by Amazon EKS, including optional model optimization.

## 🔍 Overview
- You can find the best way to serve a large language model (LLM) on your own HyperPod cluster, measured against your own traffic, with automated deployment and load testing.
- The feature is called **inference recommendations** and is available starting today on HyperPod clusters orchestrated by Amazon EKS.

## 🧩 How it works
- A recommendation job has three parts:
  1. **One‑time setup** that lets SageMaker AI act on your cluster.
  2. **Benchmark node** that the job adds and removes for each run.
  3. **Load generator** that runs in your account and VPC.
- You create a job with the `CreateAIRecommendationJob` API and include `ComputeSpec.ClusterConfig` to target your HyperPod cluster.
- The stack creates an IAM execution role, a caller policy, and (for the first cluster in a VPC) a security group for the load generator.
- On the cluster it creates the chosen namespace, grants the execution role write access in that namespace, read access to nodes, pods and priority classes, and adds a `PriorityClass` with value 0 and pre‑emption policy Never for the benchmark pods.
- If the cluster lacks an IAM OIDC provider, the stack creates one.
- SageMaker AI assumes the execution role, verifies cluster access, and confirms the setup is in place.

## ⚙️ Key details
- **Five model settings** that affect throughput and response speed:
  - serving container
  - number of GPUs a model copy spans (tensor parallelism)
  - whether to use speculative decoding
  - number of model copies per instance
  - number of requests each copy takes at once
- The recommendation job narrows candidate containers, tensor‑parallelism degrees, and batch sizes, then applies the model optimization that matches your goal:
  - **Throughput** → EAGLE 3 speculative decoding draft model
  - **Latency** → kernel tuning
- Each candidate is benchmarked with NVIDIA AIPerf, and a ranked list of deployment‑ready recommendations (including measurements) is returned.
- With `OptimizeModel` set to true, the job runs an optimization job in your account (counts against your training‑job quota) and writes output to Amazon S3.
- Speculative decoding can run on a different instance type from the benchmark node.
- The job adds the benchmark node only after optimization jobs finish, so no cluster node waits on them.
- A cost‑goal runs neither speculative decoding nor kernel tuning.
- If an instance type does not support an optimization, that technique is omitted from the recommendations.
- The first job on an instance type adds an instance group for that type using the lifecycle configuration of an existing group; later jobs reuse the group, adding one node per candidate.
- Each candidate configuration runs as a Kubernetes Deployment and Service in your namespace, one at a time, pulling any tuned kernels or draft model from S3 along with the weights.
- The load generator sends workload at increasing concurrency levels and records TTFT, inter‑token latency, request latency, and request and token throughput.
- Example benchmark: running Llama‑3.2‑3B‑Instruct on a new `ml.g7.12xlarge` node took **12 minutes** before the first test request, and load testing three configurations took an additional **58 minutes**.

## 🚀 Availability
- Starting today, inference recommendations is available on HyperPod clusters orchestrated by Amazon EKS, including model optimization.
- Setup requires one AWS CloudFormation stack per cluster.
- The feature replaces the previous workflow where benchmarks ran on SageMaker‑provisioned instances and HyperPod teams manually converted recommendations into Kubernetes manifests.

## 💡 Why it matters
- Provides end‑to‑end, traffic‑aware benchmarking and deployment recommendations without manual manifest creation.
- Allows users to optimize for throughput, latency, or cost using the same automated loop.
- Keeps measurements reliable by discarding any that were disturbed by other workloads and stores the final deployment specifications in Amazon S3 for reuse.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/30/ML-22347-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/30/ML-22347-2.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/30/ML-22347-3.jpg)

#SageMaker #HyperPod #InferenceOptimization

---

*Source: [Amazon SageMaker Optimized Generative AI inference recommendations are now available on your Amazon SageMaker HyperPod clusters | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/)*
