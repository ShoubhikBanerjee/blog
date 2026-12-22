---
title: "Amazon Bedrock AgentCore evaluation adds dataset generation for LLM judges"
slug: "amazon-bedrock-agentcore-evaluation-adds-dataset-generation-for-llm-judges"
description: "Amazon Bedrock AgentCore evaluation, now in public preview, adds dataset generation to streamline the calibration of LLM-as-a-judge (LLMaaJ) systems. This new capability allows teams to convert..."
date: 2026-12-22T12:07:54+05:30
tags: [AmazonBedrock, AIagents, LLM, Evaluation]
categories: ["AI", "AI Agents", "Machine Learning", "Data Engineering"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/21/ML-21844-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon Bedrock AgentCore evaluation adds dataset generation for LLM judges

Amazon Bedrock AgentCore evaluation, now in public preview, adds dataset generation to streamline the calibration of LLM-as-a-judge (LLMaaJ) systems. This new capability allows teams to convert stored agent sessions into test scenarios, addressing previous bottlenecks in manual review.

## 🧩 How it works

LLMaaJ uses a large language model to review and score the responses of non-deterministic systems. Unlike purely deterministic checks, LLMaaJ requires reasoning to evaluate context, accuracy, and tone. A judge is considered aligned when its scores mirror how Subject Matter Experts (SMEs) evaluate the same response against specific business requirements.

- **Session Selection:** You can list up to 25 session IDs and 25 trace IDs, or filter sessions by span attributes, turn counts, and evaluation scores.
- **Scenario Types:** 
  - *FIXED scenarios* retain the exact turns of the real conversation, useful for calibration.
  - *DYNAMIC scenarios* describe a simulated user, suitable for other testing purposes.
- **APIs:** Generation is initiated via the StartDatasetGeneration API, with progress checked using GetDatasetGeneration. Each run writes up to 1,000 scenarios by default (configurable between 1 and 1,000).
- **Data Extraction:** For FIXED scenarios, the generation process can copy observed agent responses into `expected_response` and tool calls into `expected_trajectory`.

## 💡 Why it matters

Before this update, building a calibration set from production traffic required manually searching Amazon CloudWatch traces and copying inputs into test cases. This new feature allows teams to continuously evaluate agent interactions at a scale that manual review cannot sustain.

In the insurance claims example, an agent might list necessary documents clearly but fail to verify policy coverage or flag a case for specialist review. A general-purpose judge might score this response highly due to its clarity, whereas an SME would identify it as a failure. By generating calibration sets from actual user interactions, teams can refine their LLM judges only when comparisons reveal material disagreements with SME scores. Finally, both the judge and dataset are versioned to ensure future agent changes are measured against a consistent standard.

#AmazonBedrock #AIagents #LLM #Evaluation

---

*Source: [Calibrate LLM judges with human experts using dataset generation in Amazon Bedrock AgentCore evaluation | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/calibrate-llm-judges-with-human-experts-using-dataset-generation-in-amazon-bedrock-agentcore-evaluation/)*
