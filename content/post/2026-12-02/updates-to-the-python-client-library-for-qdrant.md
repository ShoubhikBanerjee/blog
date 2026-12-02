---
title: "Updates to the Python Client Library for Qdrant"
slug: "updates-to-the-python-client-library-for-qdrant"
description: "The Python client library for the Qdrant vector search engine has received updates detailing its features, local mode execution, and inference capabilities."
date: 2026-12-02T18:13:21+05:30
tags: [Qdrant, Python, VectorSearch, Embeddings, Database]
categories: ["AI", "Vector Databases", "Python", "Artificial Intelligence", "Software Development"]
image: "https://avatars.githubusercontent.com/u/73504361?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Updates to the Python Client Library for Qdrant

The Python client library for the Qdrant vector search engine has received updates detailing its features, local mode execution, and inference capabilities.

## 🔍 Overview
- Python client library and SDK for the Qdrant vector search engine.
- Library contains type definitions for all Qdrant API and allows making both Sync and Async requests.
- REST client decodes responses faster with orjson.

## ⚙️ Key details
- Local mode: Run the same code locally without running a Qdrant server, useful for development, prototyping, testing, and CI/CD pipelines.
- Run in Colab or Jupyter Notebook with no extra dependencies required, and simply switch to server mode when you need to scale.
- Inference API: Seamlessly create embeddings and use them in Qdrant, using FastEmbed locally or remotely with models available in Qdrant Cloud.
- FastEmbed: A library for creating fast vector embeddings on CPU, based on ONNX Runtime, and allows running inference on CPU and GPU.

## 💡 Why it matters
- Type hints for all API methods.
- REST and gRPC support.
- Minimal dependencies.
- Extensive test coverage.
- Additional helper methods for frequently required operations, such as initial collection uploading.

#Qdrant #Python #VectorSearch #Embeddings #Database

---

*Source: [qdrant/qdrant-client](https://github.com/qdrant/qdrant-client)*
