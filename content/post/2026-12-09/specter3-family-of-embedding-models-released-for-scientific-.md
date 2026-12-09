---
title: "SPECTER3 family of embedding models released for scientific search"
slug: "specter3-family-of-embedding-models-released-for-scientific-search"
description: "SPECTER3, a family of embedding models designed for scientific papers and patents, has been released alongside SPECTER-Bench, a collection of datasets and tasks for evaluating scientific search and..."
date: 2026-12-09T22:09:01+05:30
tags: [SPECTER3, EmbeddingModels, SemanticScholar, ScientificSearch]
categories: ["AI", "Natural Language Processing", "Information Retrieval", "Machine Learning"]
image: "https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/UVYoZDibbfOsHTn8i1wGv.png"
author: "Shoubhik Banerjee"
draft: false
---

# SPECTER3 family of embedding models released for scientific search

SPECTER3, a family of embedding models designed for scientific papers and patents, has been released alongside SPECTER-Bench, a collection of datasets and tasks for evaluating scientific search and patent retrieval systems. This update builds upon the legacy of SPECTER2, which has been downloaded more than 12 million times from Hugging Face and remains a widely used model for literature search and reviewer matching.

## 🔍 Overview
Embedding models convert text into numerical vectors, allowing search systems to compare documents across large corpora. While modern large language model-based embedders now outperform SPECTER2 on general scientific retrieval, SPECTER3 is specifically adapted to handle the kinds of searches performed by scientists and AI research agents. It supports various applications, including the Asta research assistants Paper Finder and Theorizer, which rely on retrieving relevant papers and passages.

## 🧩 How it works
SPECTER3 utilizes modern training approaches to enhance scientific retrieval:
- **Long-Context Processing:** Unlike SPECTER2, which reads up to 512 tokens, SPECTER3 can process whole papers of up to 32,000 tokens.
- **Instruction-Based Tasking:** Instead of using adapters to switch tasks, SPECTER3 embeds each query with a task-specific instruction and compares it with papers embedded once without prompts.
- **Training Data:** The model is trained on real natural-language research queries, relevance signals (citations, clicks, quoted sections) from opt-in Asta logs, and citation relationships. It also includes patents recently added to the Semantic Scholar corpus.
- **Objectives:** Training employs a compression-aware objective suitable for large search indices, contrastive learning via the InfoNCE objective, and distillation from stronger reranking models.

## ⚙️ Key details
Four embedding models of varying sizes are available, ranging from 270 million parameters to 4 billion. The models are derived from specific base architectures:

| Model Name | Base Architecture |
| :--- | :--- |
| SPECTER3-small | Microsoft’s 270M Harrier model |
| SPECTER3-base | Microsoft’s 0.6B Harrier model |
| SPECTER3-large | Octen-Embedding-4B |
| SPECTER3-late | Perplexity’s pplx-embed-v2-late-0.6b |

SPECTER3-late uses late interaction to compare vectors for individual tokens, allowing it to match specific parts of a query to parts of a document. The team also experimented with Matryoshka learning for multi-dimensional embeddings and binary quantization to reduce bits per dimension by 32x. SPECTER-Bench provides the corresponding datasets and evaluation code for training and evaluating these systems.

## 💡 Why it matters
SPECTER3 supports the Semantic Scholar search engine, powering features such as research feeds, author name disambiguation, and paper clustering. By incorporating patent data and longer context windows, the model aims to better align with the specific retrieval needs of scientific research and peer review coordination.

![figure](https://www.datocms-assets.com/64837/1796702449-specter-bench-data-sources-dec07.png)

![figure](https://www.datocms-assets.com/64837/1796702454-specter-bench-ranking-results-dec07.png)

![figure](https://www.datocms-assets.com/64837/1796702460-specter3-compression-dec07.png)

#SPECTER3 #EmbeddingModels #SemanticScholar #ScientificSearch

---

*Source: [SPECTER3: Embeddings for scientific search and patent retrieval](https://huggingface.co/blog/allenai/specter3)*
