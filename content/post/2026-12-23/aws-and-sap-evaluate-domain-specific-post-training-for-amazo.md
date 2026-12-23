---
title: "AWS and SAP Evaluate Domain-Specific Post-Training for Amazon Nova 2 Lite"
slug: "aws-and-sap-evaluate-domain-specific-post-training-for-amazon-nova-2-lite"
description: "A joint AWS and SAP engagement post-trained and evaluated Amazon Nova 2 Lite in two sparsely covered low-resource settings: ABAP, SAP's proprietary programming language, and a proprietary dialect of..."
date: 2026-12-23T12:07:02+05:30
tags: [AmazonNova, SAP, MachineLearning, CodeLLMs]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "Enterprise Software"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/14/ML-22304-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# AWS and SAP Evaluate Domain-Specific Post-Training for Amazon Nova 2 Lite

A joint AWS and SAP engagement post-trained and evaluated Amazon Nova 2 Lite in two sparsely covered low-resource settings: ABAP, SAP's proprietary programming language, and a proprietary dialect of the SAP Ariba codebase.

## 🔍 Overview

Large language models for code perform strongly on languages well represented in public training corpora and degrade sharply on others. This skew mirrors open-source code distribution rather than production code. The joint AWS-SAP engagement explored this through an experimental evaluation using a two-stage post-training pipeline.

## ⚙️ Key details

The engagement applied and refined a training approach consisting of data preparation and a two-stage recipe:

- **CPT on raw domain text**: Imparts domain knowledge including language syntax, internal APIs, coding conventions, and repository structure. CPT data includes raw source code, documentation, architecture notes, and SFT-style data. Unwanted content like copyright notices and metadata are removed, and data is packed into 32K–64K token sequences.
- **SFT on instruction-formatted pairs**: Sharpens assistant behavior on top of the knowledge introduced during CPT. SFT data consists of instruction-formatted pairs such as code implementation requests, code-explanation tasks, and general self-instruct data, with duplicates and empty fields filtered out.

## 📊 Results

The collaboration produced measurable gains across evaluation datasets:

| Evaluation Dataset | Metric | Before Post-Training | After Post-Training |
|---|---|---|---|
| SAP Ariba Implementation | Mean CodeBLEU | 0.362 | 0.643 |
| SAP Ariba Implementation | LLM-judge pass rate | 10% | 35% |
| HumanEval-ABAP | Single-shot pass rate | 0.6% | 6.0% |
| HumanEval-ABAP | Pass rate with compiler feedback | 4.9% | 16.5% |

## 💡 Why it matters

Organizations running SAP software employ thousands of developers working in ABAP codebases and SAP-based implementations that remain invisible to general-purpose models. SAP is building an internal AI coding assistant to help developers navigate large internal codebases, implement features consistent with house conventions, explain unfamiliar code, and shorten the onboarding period for junior engineers. The experience gained through this experimental evaluation informed SAP's ongoing development of its broader domain models.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/14/ML-22304-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/14/ML-22304-2.jpg)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/14/ML-22304-3.jpg)

#AmazonNova #SAP #MachineLearning #CodeLLMs

---

*Source: [How SAP post-trained Amazon Nova for ABAP and proprietary enterprise code with Amazon Nova Forge | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/how-sap-post-trained-amazon-nova-for-abap-and-proprietary-enterprise-code-with-amazon-nova-forge/)*
