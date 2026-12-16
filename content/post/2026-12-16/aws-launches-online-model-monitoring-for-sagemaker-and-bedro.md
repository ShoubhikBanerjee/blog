---
title: "AWS Launches Online Model Monitoring for SageMaker and Bedrock"
slug: "aws-launches-online-model-monitoring-for-sagemaker-and-bedrock"
description: "AWS has introduced online model monitoring for Amazon SageMaker AI and Amazon Bedrock, enabling continuous evaluation of production LLM responses against defined quality criteria."
date: 2026-12-16T18:08:19+05:30
tags: [AWS, SageMaker, LLM, ModelMonitoring, Bedrock]
categories: ["AI", "Machine Learning", "Cloud Computing", "AI Agents", "Observability"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/14/ML-22421-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# AWS Launches Online Model Monitoring for SageMaker and Bedrock

AWS has introduced online model monitoring for Amazon SageMaker AI and Amazon Bedrock, enabling continuous evaluation of production LLM responses against defined quality criteria.

## 🔍 Overview
The system samples model requests and responses on a schedule as frequently as every 5 minutes. It scores each response with an evaluator and checks it against a user-defined pass condition. Results, including per-trace outcomes and the evaluator’s reasoning, are written to Amazon CloudWatch where alarms can be configured.

## 🧩 How it works
The monitoring process involves capturing traces, evaluating them, and reporting results:
- **Trace Capture**: The endpoint writes each request and response as OpenTelemetry spans to the Amazon CloudWatch Logs group `/aws/sagemaker/Endpoints/<endpoint-name>/traces`.
- **Evaluation**: Each run reads traces captured since the previous run, sends sampled requests and responses to evaluators (such as a judge on Amazon Bedrock or a custom Lambda scorer), and applies a pass score to mark traces as passed, failed, or unevaluable.
- **Reporting**: Per-trace results and summary pass rates are stored in an `sm-eval-results` stream within the traces log group, with corresponding metrics in CloudWatch.

Evaluators can be a built-in large language model (LLM) judge, a custom LLM-as-a-judge prompt, or a custom scorer written as an AWS Lambda function. The system defines "good enough" through one or more evaluators, such as built-in faithfulness, helpfulness, and tone judges, paired with specific pass conditions (e.g., a faithfulness score of 3 or higher). These criteria are versioned, ensuring every result traces back to the specific criteria version used.

## ⚙️ Key details
- **Supported Environments**: Monitors models on SageMaker AI endpoints and Amazon Bedrock.
- **Variant Scoring**: On an endpoint, it can score each variant separately, including a shadow variant that receives a copy of production traffic.
- **Security and Retention**: Since traces hold full prompts and responses, users should set a retention period on the log group, encrypt it with an AWS Key Management Service (AWS KMS) key, and limit access.
- **Resource Requirements**: Online model monitoring adds one new SageMaker AI resource: the monitoring configuration.
- **Integration**: Works with trace capture on the endpoint and evaluation criteria stored in the account’s AI Registry hub.

## 💡 Why it matters
AWS demonstrated an end-to-agent-guided experience that moves from business tasks to production models tuned for quality, cost, and latency. In a test case involving a policy-grounded ecommerce support assistant running Qwen3-32B, the system detected a simulated retrieval bug that dropped four of six policy sections. This caused the production helpfulness pass rate to fall from 80 percent to 36 percent in one 5-minute window, while tone remained at 100 percent. The agent confirmed that every request in the bug window carried only two of the six policy sections.

Additionally, a cheaper Qwen3-8B model run as a shadow was found to be less faithful to the policy, incorrectly answering "Yes" to prohibited returns and cancellations. The agent exported these failed traces to build training data, fine-tuned the 8B model, and evaluated versions on 234 held-out questions. The second fine-tuning iteration matched production quality checks and outperformed production in correct yes/no answers according to a custom code evaluator.

#AWS #SageMaker #LLM #ModelMonitoring #Bedrock

---

*Source: [Monitor, compare, and improve models with generative AI online model monitoring in SageMaker AI optimizer | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/monitor-compare-and-improve-models-with-generative-ai-online-model-monitoring-in-sagemaker-ai-optimizer/)*
