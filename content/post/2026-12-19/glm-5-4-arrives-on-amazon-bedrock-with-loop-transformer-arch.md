---
title: "GLM 5.4 Arrives on Amazon Bedrock with Loop Transformer Architecture"
slug: "glm-5-4-arrives-on-amazon-bedrock-with-loop-transformer-architecture"
description: "Z.ai’s latest flagship model, GLM 5.4, is now available on Amazon Bedrock. This update introduces a new architecture and expanded multimodal capabilities, allowing developers to run inference without..."
date: 2026-12-19T12:07:39+05:30
tags: [AmazonBedrock, GLM54, Zai, AITransformer, AWS, CodingAgents]
categories: ["AI", "Large Language Models", "AI Infrastructure", "Software Development Tools", "Multimodal AI"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/16/ML-22504-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# GLM 5.4 Arrives on Amazon Bedrock with Loop Transformer Architecture

Z.ai’s latest flagship model, GLM 5.4, is now available on Amazon Bedrock. This update introduces a new architecture and expanded multimodal capabilities, allowing developers to run inference without managing underlying model-serving infrastructure.

## 🔍 Overview
GLM 5.4 is built on the GLM 5 family and is specifically designed for coding and multi-step reasoning tasks. Z.ai describes it as its first flagship model utilizing a loop transformer architecture. The model supports image and video inputs, a capability that was not supported in the previous version, GLM 5.3.

## 🧩 How it Works
The loop transformer architecture operates by running a shared block of 28 layers twice. The second pass refines the results of the first pass without duplicating the model's weights. Z.ai also frames this capability under a broader approach called "generalized coding," which uses code generation beyond conventional software projects to produce artifacts such as designs, games, and videos. In this context, a coding agent can use the model to plan changes, interact with tools, and revise outputs based on test results.

## ⚙️ Key Details
*   **Data Security:** Inference stays entirely within the AWS data boundary. Amazon Bedrock uses a zero operator access (ZOA) data security model. Z.ai has no access to user prompts, completions, or logs, and user data is not used for model training.
*   **Access Control:** Users can call the model through cross-Region inference profiles. The Global profile routes requests to supported commercial AWS Regions worldwide, while the US geographic profile restricts inference to supported US Regions.
*   **Guardrails:** Developers can utilize Amazon Bedrock Guardrails, Policy in Amazon Bedrock AgentCore, and AWS Greenlight (currently in preview) to prevent AI agents from taking unexpected or high-risk actions.

## 🚀 Availability
GLM 5.4 is accessible through managed, pay-per-token inference APIs on Amazon Bedrock. The following prerequisites and tools are supported for integration:

*   **Prerequisites:** 
    *   An AWS account with access to GLM 5.4 in supported source Regions.
    *   AWS CLI installed.
    *   Python 3.11 or later for Python examples.
    *   OpenCode v2 for coding assistant demos.
    *   AWS credentials with IAM permissions to invoke the selected inference profile.
*   **Integration Tools:**
    *   Official libraries such as Amazon Bedrock token generator (Python) or @aws/bedrock-token-generator (JavaScript/TypeScript) to generate short-lived bearer tokens.
    *   The `openai` Python library supports the Responses API via `chat.responses.create(...)`.
    *   OpenCode, an open-source, model-agnostic coding agent, can connect via its native Amazon Bedrock provider using AWS CLI credentials without requiring an API key.

#AmazonBedrock #GLM54 #Z.ai #AITransformer #AWS #CodingAgents

---

*Source: [Introducing GLM 5.4 on Amazon Bedrock | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/)*
