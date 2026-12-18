---
title: "Databricks Announces General Availability of Decisions API and Multi-modal Support"
slug: "databricks-announces-general-availability-of-decisions-api-and-multi-modal-support"
description: "Databricks has announced the general availability of the Databricks Decisions API and new multi-modal support. This update introduces a specialized interface designed to replace hard-coded rules and..."
date: 2026-12-18T22:09:11+05:30
tags: [Databricks, DecisionsAPI, MachineLearning, EnterpriseAI, DataEngineering]
categories: ["AI", "Machine Learning", "AI Infrastructure", "Data Management", "Enterprise Software"]
image: "https://www.databricks.com/sites/default/files/2026-12/image3.png"
author: "Shoubhik Banerjee"
draft: false
---

# Databricks Announces General Availability of Decisions API and Multi-modal Support

Databricks has announced the general availability of the Databricks Decisions API and new multi-modal support. This update introduces a specialized interface designed to replace hard-coded rules and human gates with dynamic decision-making in applications, leveraging governed data tables and volumes for batch processing.

## 🧩 How it Works
The Decisions API is a specialized interface that differs from general-purpose LLMs, focusing specifically on classification, scoring, and routing. It processes text, structured data, or images, returning a probability, a choice, or a score for each question. The API supports three question types, which can be mixed in a single call. 

- **Real-time Execution**: Averages 70 ms per request, enabling sub-second execution for fast situational context.
- **Batch Processing**: Uses rich historical and domain context from Databricks tables and volumes to process millions of records in minutes.
- **Input Handling**: Answers questions about text, structured data, or images.
- **Output**: Returns a probability, a choice, or a score.

## 📊 Performance and Cost
The Decisions API is positioned as a cost-effective alternative to frontier models for specific decision tasks. 

- **Speed and Cost**: It is on average 28x faster and 10x lower cost than Gemini 3.8 Flash, GPT-6 Luna, and Claude Haiku 5.5.
- **Accuracy**: Achieved the highest accuracy with a median latency of 70 ms in a 1,200-question benchmark derived from public datasets and synthetic scenarios.
- **Comparison**: Evaluated on the Pareto frontier against models from Microsoft, OpenAI, Cloudflare, TypeSafe AI, and Databricks.

## 🔒 Security and Data Handling
The API operates within specific security boundaries to handle enterprise data.

- **Data Location**: Inputs are processed inside the Databricks security perimeter.
- **Storage**: Databricks does not store the inputs passed to the function; it keeps only run metadata, such as the Databricks Runtime version.

## 💡 Why It Matters
The Decisions API targets scenarios where general-purpose LLMs are inefficient or overkill. Users are encouraged to reach for decision models when:

- Calling frontier models for classification.
- Writing rules against a select number of fields when richer context is available.
- Adding if/else branches to handle edge cases.
- Building workflows that block on human judgment.

By using the Decisions API, teams can simplify code and build more intelligent software. For tasks requiring content generation or precise control over prompts and output formats, Databricks recommends using a general-purpose LLM through `ai_query` or task-specific AI Functions.

## 🚀 Availability
The Databricks Decisions API is generally available today. Users can access it via REST API or SQL for real-time and large-scale data applications. Note that availability varies by region, so users must verify regional support.

#Databricks #DecisionsAPI #MachineLearning #EnterpriseAI #DataEngineering

---

*Source: [The Databricks Decisions API is now generally available: 28x faster and 10x cheaper than frontier LLMs](https://www.databricks.com/blog/databricks-decisions-api-now-generally-available-28x-faster-and-10x-cheaper-frontier-llms)*
