---
title: "k-graph-saas launches self-hosted multi-tenant knowledge graph platform"
slug: "k-graph-saas-launches-self-hosted-multi-tenant-knowledge-graph-platform"
description: "A new multi-tenant knowledge graph SaaS named **k-graph-saas** has been released, designed for team collaboration with isolated knowledge bases, graphs, and permission boundaries. It supports private..."
date: 2026-12-19T22:07:48+05:30
tags: [KnowledgeGraphs, GraphRAG, Docker, Neon4j, Milvus, SelfHostedAI]
categories: ["AI", "Knowledge Graphs", "GraphRAG", "Self-Hosted AI", "Developer Tools"]
image: "https://avatars.githubusercontent.com/u/145995558?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# k-graph-saas launches self-hosted multi-tenant knowledge graph platform

## 🔍 Overview
A new multi-tenant knowledge graph SaaS named **k-graph-saas** has been released, designed for team collaboration with isolated knowledge bases, graphs, and permission boundaries. It supports private deployment via Docker Compose, ensuring that data, models, and keys remain within the user's own environment.

## 🧩 How it works
The system processes documents through a pipeline that combines Large Language Models (LLM) with graph and vector databases:
- **Ingestion:** Supports automatic parsing, chunking, and vector indexing for PDF, Word, PPT, Excel, Markdown, and web pages.
- **Extraction:** LLMs extract entities and relations from document chunks and write them into Neo4j to form a knowledge graph.
- **Retrieval:** Uses vector search to locate entry nodes in Milvus, then expands context by traversing the graph. It also features a "Local+Global RRF dual-layer graph retrieval" and a "fact conflict radar across historical frames."
- **Analysis:** Capabilities include 1–8 hop path analysis, reverse traversal, locating source line numbers, and exporting Markdown evidence with optional AI explanations.

## ⚙️ Key details
The platform implements advanced graph analytics and security features:

| Feature | Description |
| :--- | :--- |
| **Graph Algorithms** | Fuses community discovery and PageRank for hub/cross-community bridge identification (GraphRAG paradigm). |
| **Health Check** | Provides a 0–100 graph health assessment (Cognee paradigm). |
| **Permissions** | Three-level access control for users, departments, and shared scopes; isolates knowledge bases, graphs, Skills, and models by tenant. |
| **RAG Evaluation** | Built-in retrieval testing and RAG evaluation tools. |
| **Sandboxing** | Each agent execution runs in an independent temporary container with a persistent working directory; no extra KVM node preparation is required. |

## 🚀 Availability
- **Deployment:** Self-hosted via Docker Compose. Requires Git, Docker Engine, Docker Compose v2, and a valid LLM API key (e.g., SiliconFlow).
- **Setup:** Initialize with `docker compose --profile container up --build -d`. The setup script generates independent application security keys, runner authentication keys, and instance identifiers.
- **Architecture Baseline:** The main branch is based on the Yuxi 0.8 architecture. It is designed for new deployments; automatic upgrades for old databases, indexes, and file layouts are not provided. Users should use an independent data directory for trials.

#KnowledgeGraphs #GraphRAG #Docker #Neon4j #Milvus #SelfHostedAI

---

*Source: [KrisWuli006/k-graph-saas](https://github.com/KrisWuli006/k-graph-saas)*
