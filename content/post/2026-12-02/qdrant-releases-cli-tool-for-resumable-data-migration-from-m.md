---
title: "Qdrant releases CLI tool for resumable data migration from multiple vector stores"
slug: "qdrant-releases-cli-tool-for-resumable-data-migration-from-multiple-vector-stores"
description: "Qdrant has introduced a command‑line interface (CLI) tool that enables resumable migration of vector data from a wide range of source databases into Qdrant collections."
date: 2026-12-02T22:12:35+05:30
tags: [Qdrant, DataMigration, VectorSearch]
categories: ["AI", "Databases", "Data Engineering", "Machine Learning"]
image: "https://avatars.githubusercontent.com/u/73504361?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Qdrant releases CLI tool for resumable data migration from multiple vector stores

Qdrant has introduced a command‑line interface (CLI) tool that enables resumable migration of vector data from a wide range of source databases into Qdrant collections.

## 🔍 Overview
- The tool supports resumable transfers, allowing migration to continue after interruptions.
- It can run on any machine that can reach both the source and the Qdrant endpoint.
- For best performance, a machine with a fast network and low latency to both endpoints is recommended.

## ⚙️ Key details
- **Distribution**: Available as a container image and as a standalone binary.
- **Container image**: Runs on any system with Docker, Podman, or similar runtimes. Example commands in the README use Docker.
- **Binary**: Install via Homebrew on macOS/Linux (`brew install qdrant/tap/qdrant-migration`) or download a release archive from GitHub and place the binary in your PATH.
- **Source support**: The binary supports every listed source except FAISS, which is only available in the container image.
- **Environment**: Environment variables such as AWS credentials are read from the shell.
- **Configuration defaults**:
  - Qdrant gRPC URL: `http://localhost:6334`
  - Optional Qdrant API key.
  - Field for Chroma IDs in Qdrant: `__id__`
  - Field for Chroma documents: `document`
  - Field for Chroma URIs: `uri`
  - Distance metric defaults to the space of the Chroma collection.

## 🧩 How it works
- **Running the container**: `docker pull registry.cloud.qdrant.io/library/qdrant-migration` then `docker run --net=host --rm -it registry.cloud.qdrant.io/library/qdrant-migration …` (replace with the binary command if using the standalone version).
- **Chroma migration**: Use `--migration.batch-size` of 300 or lower because Chroma Cloud returns at most 300 records per request.
- **Pinecone migration**: Only Pinecone serverless indexes support listing all vectors for migration; the tool warns that this is a requirement.

## 🚀 Availability
- Container image: Pull from `registry.cloud.qdrant.io/library/qdrant-migration`.
- Binary: Install via Homebrew or download from GitHub Releases.
- Supported sources (binary unless noted):

| Source | Binary support |
|--------|----------------|
| Chroma | Yes |
| Pinecone | Yes |
| Milvus | Yes |
| Weaviate | Yes |
| Redis | Yes |
| MongoDB | Yes |
| OpenSearch | Yes |
| Elasticsearch | Yes |
| Azure AI Search | Yes |
| Postgres (pgvector) | Yes |
| ClickHouse | Yes |
| Amazon S3 Vectors | Yes |
| Amazon DynamoDB | Yes |
| Turbopuffer | Yes |
| FAISS | No (container only) |
| Apache Solr | Yes |
| Another Qdrant instance | Yes |


#Qdrant #DataMigration #VectorSearch

---

*Source: [qdrant/migration](https://github.com/qdrant/migration)*
