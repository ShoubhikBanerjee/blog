---
title: "Neo4j Launches Experimental Project to Transform Unstructured Data into Knowledge Graphs Using LLMs"
slug: "neo4j-launches-experimental-project-to-transform-unstructured-data-into-knowledge-graphs-using-llms"
description: "Neo4j Labs has introduced an experimental project that leverages Large Language Models (LLMs) and the LangChain framework to transform unstructured data — including PDFs, DOCs, TXTs, YouTube videos,..."
date: 2026-12-02T12:12:24+05:30
tags: [KnowledgeGraph, Neo4j, LLM, LangChain, DataTransformation]
categories: ["AI", "Artificial Intelligence", "Database Technology", "Data Engineering", "Natural Language Processing"]
image: "https://avatars.githubusercontent.com/u/42673396?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Neo4j Launches Experimental Project to Transform Unstructured Data into Knowledge Graphs Using LLMs

Neo4j Labs has introduced an experimental project that leverages Large Language Models (LLMs) and the LangChain framework to transform unstructured data — including PDFs, DOCs, TXTs, YouTube videos, and web pages — into structured Knowledge Graphs stored in Neo4j. This first-time development enables users to upload files from local machines, Google Cloud Storage, S3 buckets, or web sources, select preferred LLM models, and generate Knowledge Graphs with extracted nodes, relationships, and properties.

## 🧩 How it Works

The application processes unstructured content and converts it into a structured format by:

- Extracting nodes, relationships, and their properties using LLMs
- Applying custom or existing schemas to guide graph generation
- Storing the resulting Knowledge Graph in Neo4j for visualization and analysis in Neo4j Bloom

Users can view graphs from specific or multiple data sources simultaneously and interact with their data through conversational queries, retrieving response metadata as needed.

## ⚙️ Key Details

| Requirement | Specification |
|------------|---------------|
| Neo4j Version | 5.23 or later |
| APOC | Required |
| Neo4j Aura | Supported (including free tier) |
| Backend Deployment | Separate from frontend when using Neo4j Desktop |

The backend utilizes Cypher variable-scope subquery syntax (`CALL (variable) { ... }`), a feature exclusive to Neo4j 5.23 and not available in earlier 5.x releases such as 5.20. To set up the backend, users must create a `.env` file by copying `backend/example.env` and configure environment variables like `TRACK_USER_USAGE` to enable token tracking per user and database connection.

For standalone chat functionality, users can access the `/chat-only` route, which provides a dedicated conversational interface.

## 🚀 Availability

Available as an experimental Neo4j Labs project, this tool is not part of Neo4j’s officially supported product lineup. It requires Neo4j Database 5.23 or later, along with APOC installation. Docker-compose is unsupported for Neo4j Desktop deployments.

## 💡 Why it Matters

By converting unstructured data into queryable Knowledge Graphs, this project empowers organizations to:

- Unlock insights hidden in documents, videos, and web content
- Enable natural language interactions over structured data
- Monitor and control LLM token usage via detailed tracking APIs
- Leverage vector embeddings from models by OpenAI, Gemini, Amazon Titan, and Sentence Transformers

Embedding models can be selected in the frontend and saved to user profiles when token tracking is enabled, or preconfigured in the backend using `EMBEDDING_MODEL` and `EMBEDDING_PROVIDER` environment variables.

#KnowledgeGraph #Neo4j #LLM #LangChain #DataTransformation

---

*Source: [neo4j-labs/llm-graph-builder](https://github.com/neo4j-labs/llm-graph-builder)*
