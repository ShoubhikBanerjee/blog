---
title: "AI Anytime Launches Open Source RAG Demo Using BioMistral 7B"
slug: "ai-anytime-launches-open-source-rag-demo-using-biomistral-7b"
description: "An open-source Retrieval-Augmented Generation (RAG) implementation has been developed by AI Anytime to explore new Large Language Model (LLM) use cases at the edge. The demo application is intended..."
date: 2026-12-02T12:12:24+05:30
tags: [BioMistral, RAG, OpenSource, Qdrant, LangChain, LlamaCPP]
categories: ["AI", "Generative AI", "Large Language Models", "Open Source AI"]
image: "https://avatars.githubusercontent.com/u/30049737?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# AI Anytime Launches Open Source RAG Demo Using BioMistral 7B

An open-source Retrieval-Augmented Generation (RAG) implementation has been developed by AI Anytime to explore new Large Language Model (LLM) use cases at the edge. The demo application is intended to run locally and is not recommended for use as a production-grade medical chatbot.

## 🧩 How it works

The application uses an open-source stack designed for local execution:

* **Orchestration Frameworks:** Langchain and Llama CPP run the application flow.
* **Large Language Model:** The application leverages the INT4 version of the BioMistral-7B model in GGUF format.
* **Embedding Model:** PubMedBert is used as the embedding model to process document collections.
* **Vector Database:** Qdrant is used as a self-hosted vector database to store and retrieve document embeddings.

## ⚙️ Key details

The implementation was configured and run on a specific hardware and software stack:

| Component | Specification |
| --- | --- |
| Processor | Intel® Core™ Ultra 7 165H |
| OS | Windows 11 Pro 23H2 |
| RAM | 64GB |
| Python | Python 3.11.9 |

## 🚀 Setup and execution

Setting up the application requires executing the following steps:

1. Install the Microsoft Visual C++ compiler toolset, which is required to install llama-cpp-python.
2. Clone the project repository.
3. Create a Python virtual environment and install the dependencies.
4. Download the INT4 version of the BioMistral-7B model in GGUF format.
5. Download the embedding model.
6. Install Docker Desktop for Windows, with optional proxy settings.
7. Create the Qdrant container.
8. Access the Qdrant Dashboard using `http://localhost:6333/dashboard`.
9. Create embeddings for the new documents in the data folder.
10. Check the newly created Collection on the Qdrant Dashboard.
11. Run the application.

Tutorials for this project are available on the AI Anytime YouTube channel.

#BioMistral #RAG #OpenSource #Qdrant #LangChain #LlamaCPP

---

*Source: [AIAnytime/Medical-RAG-using-Bio-Mistral-7B](https://github.com/AIAnytime/Medical-RAG-using-Bio-Mistral-7B)*
