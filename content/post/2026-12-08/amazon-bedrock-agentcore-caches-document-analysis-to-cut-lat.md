---
title: "Amazon Bedrock AgentCore Caches Document Analysis to Cut Latency"
slug: "amazon-bedrock-agentcore-caches-document-analysis-to-cut-latency"
description: "Enterprise teams often spend hours searching through technical manuals and compliance documents. While conversational agents help, conventional implementations re-download, re-extract, and re-render..."
date: 2026-12-08T18:10:43+05:30
tags: [AmazonBedrock, AIAgents, CloudComputing, LatencyOptimization]
categories: ["AI", "AI Agents", "Cloud Infrastructure", "Developer Tools"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/27/ML-20951-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon Bedrock AgentCore Caches Document Analysis to Cut Latency

Enterprise teams often spend hours searching through technical manuals and compliance documents. While conversational agents help, conventional implementations re-download, re-extract, and re-render documents on every follow-up question, adding 5–12 seconds of redundant processing per turn even when the document has not changed.

## 🧩 How it works

A new multi-tiered cache architecture built on Amazon Bedrock AgentCore addresses this inefficiency. The agent runs on AgentCore runtime and caches extracted work in Amazon ElastiCache using the document content hash as the key. The architecture breaks the agent's work into four layers ordered by cost and frequency of reuse:

*   **File Re-download:** Raw documents are fetched from Amazon S3 on each turn.
*   **Text Re-extraction:** Every page is re-parsed or scanned through OCR/vision models.
*   **Page Re-rasterization:** Pages are rendered to bitmaps for the vision model.
*   **Unfiltered Image Payloads:** Page images are sent to the vision model regardless of relevance.

The agent computes each layer once on the first turn and serves it from cache on subsequent turns. It checks tiers from cheapest to most expensive, stopping at the first tier that can answer the question.

## ⚙️ Key details

On the first turn, the agent fetches files from Amazon S3 and extracts text using local libraries like PDF parsers or Tesseract OCR. This text is cached under a `file:{id}:text` key and read in under 1 millisecond on subsequent turns. A low-cost foundation model also produces a compact, structured summary of the document, which is cached because it produces the same output for the same document every time.

In internal tests, follow-up response times dropped from 3–12 seconds to under 1 millisecond. For a 10-turn session, this approach avoided 8–30 seconds of cumulative latency. A targeted question used about one-ninth of the image payload, and sub-millisecond cache reads replaced a 5–6 second vision call.

## 💡 Why it matters

Conventional agents run the same pipeline on every turn, regardless of whether the document changed. For enterprise users running 5–20 question sessions, four operations repeat on every single question, adding significant latency and cost. For a 150-page scanned engineering manual, avoiding file re-downloads saves 800–3,000 ms of wasted work per turn. As the conversation goes on, the cost per turn falls because the agent leverages cached data instead of reprocessing unchanged content.

#AmazonBedrock #AIAgents #CloudComputing #LatencyOptimization

---

*Source: [High-performance document and image search using a multi-tiered cache with Amazon Bedrock AgentCore and Amazon ElastiCache | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/high-performance-document-and-image-search-using-a-multi-tiered-cache-with-amazon-bedrock-agentcore-and-amazon-elasticache/)*
*Source: [How Commonwealth Bank of Australia built agentic data lineage | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/how-commonwealth-bank-of-australia-built-agentic-data-lineage/)*
