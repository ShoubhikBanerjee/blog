---
title: "NMDP and AWS build AI agent validation framework for document processing"
slug: "nmdp-and-aws-build-ai-agent-validation-framework-for-document-processing"
description: "NMDP, a global nonprofit in cell therapy, and AWS have built a serverless evaluation framework on Amazon Bedrock AgentCore. This framework uses AI agents to validate intelligent document processing..."
date: 2026-12-07T22:12:04+05:30
tags: [AWS, AIAgents, DataValidation, IntelligentDocumentProcessing]
categories: ["AI", "AI Agents", "Machine Learning", "Data Management"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-20952-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# NMDP and AWS build AI agent validation framework for document processing

NMDP, a global nonprofit in cell therapy, and AWS have built a serverless evaluation framework on Amazon Bedrock AgentCore. This framework uses AI agents to validate intelligent document processing (IDP) output against configurable, natural-language business rules, allowing new document types to be onboarded without code changes.

## 🔍 Overview

Validating IDP output at scale requires checking extracted data before it is consumed by downstream systems. Extraction alone does not confirm that fields satisfy format constraints, business rules, cross-field dependencies, and external reference systems. Traditionally, this validation lives in a rule engine where every new document type or rule change requires a code change and redeployment. Domain experts often express validation logic in natural language, but a rule engine requires engineers to translate that intent into code, causing delays. The new framework is domain-agnostic and applies equally to invoices, insurance claims, and other IDP use cases.

## 🧩 How it works

The framework separates two concerns: evaluating the documents and evaluating the agent that evaluates the documents. It is designed to fit in after documents are processed, regardless of whether the data was extracted by Amazon Textract, Amazon Bedrock Data Automation, or another approach.

- **Natural Language Rules**: NMDP’s domain experts write rules as a JSON recipe.
- **AI Agent Interpretation**: The AI agents interpret these rules, autonomously discover and call validation tools, and score extraction quality.
- **Serverless Infrastructure**: The framework runs on Amazon Bedrock AgentCore, which hosts the agent without servers to manage.
- **Tool Integration**: AgentCore Gateway turns existing AWS Lambda functions into MCP tools with IAM authorization.
- **Continuous Evaluation**: AgentCore Evaluations scores the agent’s traces with built-in and custom evaluators.

In NMDP's specific use case, the framework validates Human Leukocyte Antigen (HLA) typing data for bone marrow transplant matching. HLA typing records which version of each HLA gene (the allele) a person carries at each gene position (the locus), written like A02:01. Each typing must be correct before it reaches donor matching. The workflow trigger AWS Lambda function assembles the work item in four steps: retrieving the recipe from Amazon RDS for PostgreSQL, extracting raw document text with Amazon Textract, and loading IDP output and extraction blueprints from Amazon S3.

## ⚙️ Key details

The framework serves as a validation quality layer that checks data format and business rules; it does not replace human or clinical judgment in matching.

| Component | Role |
| :--- | :--- |
| Amazon Bedrock AgentCore | Platform to build, connect, and optimize agents at scale; hosts the agent without servers |
| AgentCore Gateway | Turns existing AWS Lambda functions into MCP tools with IAM authorization |
| AgentCore Evaluations | Scores the agent’s traces with built-in and custom evaluators |
| Amazon RDS for PostgreSQL | Stores the recipe for the document type |
| Amazon S3 | Stores IDP output and extraction blueprints |

## 💡 Why it matters

This architecture eliminates the engineering bottleneck where new rules wait on code translation. By allowing domain experts to express validation logic in natural language that AI agents interpret, teams can onboard new document types without changing code. The system ensures that extracted data satisfies complex constraints before it reaches downstream systems.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/04/ML-20952-figure1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/04/ML-20952-figure2.png)

#AWS #AIAgents #DataValidation #IntelligentDocumentProcessing

---

*Source: [Building a scalable evaluation framework for intelligent document processing with Amazon Bedrock AgentCore | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/building-a-scalable-evaluation-framework-for-intelligent-document-processing-with-amazon-bedrock-agentcore/)*
