---
title: "Nice One uses Amazon Bedrock and OpenSearch to improve Arabic e-commerce search"
slug: "nice-one-uses-amazon-bedrock-and-opensearch-to-improve-arabic-e-commerce-search"
description: "Saudi Arabian e-commerce platform Nice One has updated its search experience to better handle natural Arabic queries, leveraging Amazon Bedrock and Amazon OpenSearch Service to improve relevance and..."
date: 2026-12-23T06:12:31+05:30
tags: [NiceOne, AmazonBedrock, AmazonOpenSearch, AI, Ecommerce, AWS]
categories: ["AI", "Machine Learning", "Search", "E-commerce"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/21/ML-22243-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# Nice One uses Amazon Bedrock and OpenSearch to improve Arabic e-commerce search

Saudi Arabian e-commerce platform Nice One has updated its search experience to better handle natural Arabic queries, leveraging Amazon Bedrock and Amazon OpenSearch Service to improve relevance and customer engagement.

## 🏪 Company Overview

- Nice One is a beauty and personal care e-commerce platform based in Saudi Arabia.
- It launched in 2017 on AWS and listed on the Saudi Exchange (Tadawul) as an early e-commerce company.
- The platform currently offers over 20,000 products.
- It serves more than one million daily visitors across the Kingdom and the wider Middle East and North Africa (MENA) region.

## 🛠️ Architecture and Implementation


Nice One transitioned from traditional keyword search to a semantic approach due to the limitations of keyword matching in Arabic.

- **The Problem:** Customers search in natural, everyday Arabic, using dialects, slang, and misspellings rather than exact product names, which caused standard keyword matching to return irrelevant or no results.
- **Query Rewriting:** The system rewrites customer queries using Anthropic Claude Haiku on Amazon Bedrock to interpret intent, handle Arabic nuances, and normalize misspellings.
- **Hybrid Retrieval:** Enriched queries are processed by Amazon OpenSearch Service using hybrid retrieval, which combines traditional keyword matching with vector-based semantic search using Amazon Titan Text Embeddings V2.
- **Reranking:** Search results are reordered by relevance using the Cohere Rerank model on Amazon Bedrock.
- **Caching and API:** Ranked results pass through a Valkey caching layer on Amazon ElastiCache before returning to the customer. The search API runs on Amazon Elastic Container Service (ECS).
- **Deployment:** The architecture relies on fully managed services, allowing a small team to avoid building machine learning infrastructure or hosting AI models.

## 📈 Performance and Impact

- Customer engagement increased by 10% compared to the previous keyword search, resulting in more product clicks, cart additions, and purchases.
- The system now handles more than one million searches per day.
- The move from concept to production took a matter of weeks without requiring additional operations staff.
- Customers can now successfully search using misspellings, slang, and benefit-based queries.

#NiceOne #AmazonBedrock #AmazonOpenSearch #AI #Ecommerce #AWS

---

*Source: [From keywords to intent: How Nice One built AI-powered Arabic product search on Amazon Bedrock | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/from-keywords-to-intent-how-nice-one-built-ai-powered-arabic-product-search-on-amazon-bedrock/)*
*Source: [Build a self-correcting Text-to-SQL agent with semantic caching on Amazon Bedrock | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/build-a-self-correcting-text-to-sql-agent-with-semantic-caching-on-amazon-bedrock/)*
