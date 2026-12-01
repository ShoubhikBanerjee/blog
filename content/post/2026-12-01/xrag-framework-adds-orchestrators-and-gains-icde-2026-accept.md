---
title: "XRAG Framework Adds Orchestrators and Gains ICDE 2026 Acceptance"
slug: "xrag-framework-adds-orchestrators-and-gains-icde-2026-acceptance"
description: "XRAG, a benchmarking framework designed to evaluate the foundational components of advanced Retrieval-Augmented Generation (RAG) systems, has received a new update. The framework's paper was accepted..."
date: 2026-12-01T12:07:23+05:30
tags: [RAG, Benchmarking, ICDE, LLM, Orchestrators]
categories: ["AI", "Retrieval-Augmented Generation", "AI Evaluation", "Machine Learning", "Natural Language Processing"]
image: "https://avatars.githubusercontent.com/u/142860808?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# XRAG Framework Adds Orchestrators and Gains ICDE 2026 Acceptance

XRAG, a benchmarking framework designed to evaluate the foundational components of advanced Retrieval-Augmented Generation (RAG) systems, has received a new update. The framework's paper was accepted by ICDE 2026, and recent developments include the addition of orchestrators to support agentic RAG methods.

## 🔍 Overview
XRAG provides insights into how different configurations and components impact the overall performance of RAG systems by dissecting and analyzing each core module. It supports multiple evaluation dimensions, including LLM-based evaluation, deep evaluation, and traditional metrics. The framework allows for the evaluation of retrieval quality, response faithfulness, and answer correctness.

## 🧩 How it works
The framework features a modular design with pluggable components for retrievers, embeddings, and LLMs. It supports various retrieval methods, including:
- Vector-based semantic search
- BM25-based retrieval
- Tree-structured retrieval
- Keyword-based retrieval
- Document summary retrieval

Orchestrators are used to organize and manage the execution logic and workflow of RAG components, enabling agentic RAG methods. The framework includes five types of orchestrators: sequential, conditional, iterative, parallel, and hybrid.

## ⚙️ Key details
XRAG integrates with various models and provides diverse evaluation metrics:
- **Traditional Metrics:** F1, EM, MRR, Hit@K, MAP, NDCG
- **LLM-based Metrics:** Faithfulness, Relevancy, Correctness
- **Deep Evaluation Metrics:** Contextual Precision/Recall, Hallucination, Bias

The framework supports seamless integration with OpenAI models and local models such as Qwen and LLaMA. It also includes built-in evaluation models like LlamaIndex and DeepEval, along with custom metrics. Users can utilize a command-line interface with rich options or a web UI for interactive evaluation.

## 🚀 Availability
Recent updates to the XRAG ecosystem include:
- 2026-02-24: Paper accepted by ICDE 2026.
- 2025-11-18: Addition of the SIM-rag orchestrator.
- 2025-11-05: Addition of self-rag and adaptive-rag orchestrators.
- 2025-07-18: Addition of Text Splitters, including SemanticSplitterNodeParser, SentenceSplitterNodeParser, and SentenceWindowNodeParser.
- 2025-01-09: API support added, allowing XRAG to be used as a backend service.
- 2025-01-06: Ollama LLM support added.
- 2025-01-05: Generate command added to create QA pairs from document folders.

#RAG #Benchmarking #ICDE #LLM #Orchestrators

---

*Source: [DocAILab/XRAG](https://github.com/DocAILab/XRAG)*
