---
title: "Weaviate publishes end-to-end examples and integrations repository"
slug: "weaviate-publishes-end-to-end-examples-and-integrations-repository"
description: "Weaviate has published a repository providing end-to-end examples covering various features and integrations with the platform."
date: 2026-12-04T22:07:22+05:30
tags: [Weaviate, VectorDatabase, AIIntegrations, RAG, QueryAgent]
categories: ["AI", "Databases", "AI Agents", "Vector Search", "Developer Tools"]
image: "https://avatars.githubusercontent.com/u/37794290?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Weaviate publishes end-to-end examples and integrations repository

Weaviate has published a repository providing end-to-end examples covering various features and integrations with the platform.

## 📂 Repository Contents

The repository is organized to help users ingest data and explore capabilities through ready-to-use datasets and notebooks. Key components include:

*   **Datasets**: Ready to use datasets to ingest data into Weaviate clusters.
*   **Integrations**: Notebooks showing how to use Weaviate with other technologies.
*   **Weaviate Features**: Notebooks covering vector, hybrid, and generative search, reranking, multi-tenancy, and more.
*   **Query Agent**: Notebooks showing how to build with Weaviate's Query Agent.

## 🧩 Weaviate Feature Notebooks

The repository includes specific notebooks for the following Weaviate features:

*   **Model Providers**: Use Weaviate's `nearText`, `hybrid`, and `.generate` operator with various model providers.
*   **Filters**: Narrow down search results by adding filters to queries.
*   **Search REST API**: Call bm25, near-text, near-vector, near-object, hybrid and aggregate over plain HTTP.
*   **Reranking**: Add reranking to the pipeline to improve search results.
*   **Media Search**: Use Weaviate's `nearImage` and `nearVideo` operator to search using images and videos.
*   **Classification**: Learn how to use KNN and zero-shot classification.
*   **Multi-Tenancy**: Store tenants on separate shards for complete data isolation.
*   **Multi-Vector Embeddings**: Use Weaviate with ColBERT-style embeddings to improve search results.
*   **Product Quantization**: Compress vector embeddings and reduce the memory footprint using Weaviate's PQ feature.
*   **Drop Vector Index**: Drop the index of a named vector no longer used and reclaim disk space.
*   **Evaluation**: Evaluate search systems.
*   **Rotational Quantization**: Compress vectors up to ~8x with 4-bit RQ and centering, measured against exact search.

## 🤖 Query Agent Capabilities

The Query Agent notebooks demonstrate specific query transformation capabilities:

*   **Ask**: Transforms a query into actionable searches or aggregations and provides a final answer to the question.
*   **Search**: Transforms a query into actionable searches and returns the matching Weaviate objects directly.
*   **Suggest Queries**: Suggests queries based on the data in a collection.

## 🌐 Supported Integrations

The repository covers integrations with a wide range of external technologies, categorized as follows:

| Category | Technologies |
| :--- | :--- |
| Cloud Hyperscalers | Google, AWS, NVIDIA |
| Compute Infrastructure | Modal, Replicate |
| LLM and Agent Frameworks | Agno, CrewAI, Composio, DSPy, Dynamiq, LangChain, LlamaIndex, Pydantic, Semantic Kernel, Ollama, Haystack, Modaic |
| Data Platforms | Databricks, Confluent, Box, Boomi, Spark, Unstructured, Firecrawl, Context Data, Aryn, Astronomer, Airbyte, IBM (Docling), Cardinal, Contextual AI, Chonkie, Parallel, Kestra |
| Operations | AIMon, Arize, Cleanlab, Comet, DeepEval, Langtrace, LangWatch, Nomic, Patronus AI, Ragas, TruLens, Weights & Biases |

#Weaviate #VectorDatabase #AIIntegrations #RAG #QueryAgent

---

*Source: [weaviate/recipes](https://github.com/weaviate/recipes)*
