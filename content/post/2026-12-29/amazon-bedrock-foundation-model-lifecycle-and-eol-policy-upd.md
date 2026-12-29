---
title: "Amazon Bedrock Foundation Model Lifecycle and EOL Policy Update"
slug: "amazon-bedrock-foundation-model-lifecycle-and-eol-policy-update"
description: "AWS has clarified the three-state lifecycle for foundation models on Amazon Bedrock, detailing how models transition from Active to Legacy and End-of-Life (EOL), including specific notice periods and..."
date: 2026-12-29T18:06:51+05:30
tags: [AmazonBedrock, FoundationModels, AICloud, ModelLifecycle]
categories: ["AI", "Machine Learning", "Cloud Infrastructure", "API Management"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/09/ML-22267-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon Bedrock Foundation Model Lifecycle and EOL Policy Update

AWS has clarified the three-state lifecycle for foundation models on Amazon Bedrock, detailing how models transition from Active to Legacy and End-of-Life (EOL), including specific notice periods and regional variations.

## 🔍 Overview

The update outlines a published lifecycle for foundation models on Amazon Bedrock, similar in cadence to Amazon EKS or Amazon RDS release calendars. Every model exists in one of three visible states: Active, Legacy, or End-of-Life (EOL). This lifecycle is observable in the AWS console, model cards, and specific API responses.

## 🧩 How it works

The three states are defined as follows:
- **Active**: The provider is actively maintaining the model.
- **Legacy**: The model is scheduled for retirement and has a published EOL date.
- **End-of-Life (EOL)**: After the EOL date in a Region, AWS removes the model from that Region, and requests to it fail.

For models launched on or after September 7, 2026, the model card displays an "EOL no sooner than" date and a Legacy notice period. This notice period is either 6 months or 45 days, with most models receiving 6 months. Models launched before this date follow an earlier policy: a minimum of 12 months on Amazon Bedrock and a minimum of 6 months in Legacy.

### Public Extended Access Phase

A public extended access phase begins after at least 3 months in Legacy for EOL dates after February 1, 2026. This phase operates at higher, provider-set pricing. During this phase:
- Model adoption is restricted to new customers.
- Existing workloads can lose access after 15 days of inactivity.
- Creating new Provisioned Throughput is not available.
- Model customization (fine-tuning) is restricted.
- Quota-increase requests are generally not approved.

Calling an API for a model after its EOL date returns a `ResourceNotFoundException`. For example, calling `GetFoundationModel` on Claude 3 Haiku after its November 2026 EOL returns the message: “This model version has reached the end of its life. Use an active model version instead.”

## ⚙️ Key details

Model availability and retirement dates are not uniform across all AWS Regions. The same model can carry different Legacy and EOL dates in different Regions, and a model that is Active in one Region may be scheduled for EOL in another. Consequently, for multi-Region workloads, determining when a model retires involves a matrix of dates rather than a single global date. Migration efforts that appear complete in one Region (e.g., us-east-1) may require urgent attention in others (e.g., eu-west-2 or ap-southeast-1) due to these regional discrepancies.

## 💡 Why it matters

Teams deploying foundation models on Amazon Bedrock must plan around these lifecycle changes. The system is deployed across more than 20 AWS Regions and serves millions of end users. While some workloads have remained pinned to the same foundation model since going live more than two years ago, the introduction of specific EOL dates and regional variations means that platform teams must regularly check the `modelLifecycle` field in `GetFoundationModel` and `ListFoundationModels` API responses to ensure continuity.

#AmazonBedrock #FoundationModels #AICloud #ModelLifecycle

---

*Source: [Design for fast-changing models: Managing foundation model end-of-life on Amazon Bedrock | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/)*
