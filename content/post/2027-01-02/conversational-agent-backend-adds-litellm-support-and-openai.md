---
title: "Conversational Agent Backend Adds LiteLLM Support and OpenAI-Compatible Endpoints"
slug: "conversational-agent-backend-adds-litellm-support-and-openai-compatible-endpoints"
description: "The conversational REST backend for RAG agents has been updated to support a wider range of Large Language Model providers via LiteLLM and to expose OpenAI-compatible HTTP endpoints. The system..."
date: 2027-01-02T22:07:22+05:30
tags: [RAG, LiteLLM, OpenAI, FastAPI, VectorDatabase, AIagents]
categories: ["AI", "Machine Learning", "AI Agents", "Developer Tools", "Natural Language Processing"]
image: "https://avatars.githubusercontent.com/u/57255687?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Conversational Agent Backend Adds LiteLLM Support and OpenAI-Compatible Endpoints

The conversational REST backend for RAG agents has been updated to support a wider range of Large Language Model providers via LiteLLM and to expose OpenAI-compatible HTTP endpoints. The system integrates document embedding, semantic search, and Large Language Model processing into a single backend accessible via FastAPI.

## 🧩 How it works

Retrieval-Augmented Generation enhances Large Language Models by retrieving specific documents related to a user query from an external knowledge base. This context reduces hallucinations and allows the model to answer questions about private or proprietary data. The agent includes a vector database to store and retrieve information, and the backend exposes the `POST /v1/chat/completions` and `POST /v1/responses` endpoints for clients that use the OpenAI HTTP contract. Both endpoints support non-streaming and Server-Sent Events (SSE) streaming and run the same LangGraph RAG pipeline as the primary `/rag` endpoint.

## ⚙️ Key details

The developer has decided to stop creating different services for different providers and is switching to LiteLLM, which allows the use of various providers. The configuration of the system includes several specific provider integrations and management classes:

- **LiteLLM**: Used as the central switch for accessing various model providers.
- **Cohere**: Noted for its models and free tier.
- **Ollama**: Selected for users who want to keep their data local.
- **Google AI Studio**: Integrated as a Google option suited for non-enterprise use cases.
- **EmbeddingManagement**: The class located in `src/agent/backend/services/embedding_management.py` contains placeholders for Google and OpenAI embedding providers, intended as extension points for direct implementation.
- **Model Alias and Collection**: The public model alias and collection are configured independently. The request model must equal `OPENAI_COMPATIBLE_MODEL`.
- **Retrieval Control**: The system never selects a Qdrant collection per request; retrieval always uses the server-controlled `QDRANT_COLLECTION_NAME`.

## 🚀 Availability

To run the complete system with Docker, users must first create a `.env` file from the `template.env` and set the necessary API keys. The absolutely necessary keys must be configured in this environment file. The system is then started using the provided Docker command, exposing the REST API for client interaction.

#RAG #LiteLLM #OpenAI #FastAPI #VectorDatabase #AIagents

---

*Source: [mfmezger/conversational-agent-langchain](https://github.com/mfmezger/conversational-agent-langchain)*
