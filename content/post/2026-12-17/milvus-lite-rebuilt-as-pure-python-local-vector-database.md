---
title: "Milvus Lite rebuilt as pure Python local vector database"
slug: "milvus-lite-rebuilt-as-pure-python-local-vector-database"
description: "Milvus Lite has been rebuilt from scratch as a lightweight, pure Python version of Milvus for local development, notebooks, tests, and small-scale AI applications. Instead of wrapping the full C++..."
date: 2026-12-17T18:15:59+05:30
tags: [Milvus, VectorDatabase, Python, AIInfrastructure]
categories: ["AI", "Data Engineering", "Machine Learning", "Developer Tools", "Artificial Intelligence"]
image: "https://avatars.githubusercontent.com/u/51735404?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Milvus Lite rebuilt as pure Python local vector database

Milvus Lite has been rebuilt from scratch as a lightweight, pure Python version of Milvus for local development, notebooks, tests, and small-scale AI applications. Instead of wrapping the full C++ Milvus core, this new generation uses a local LSM-style storage engine to provide a familiar `pymilvus` API through a local `.db` file or an embedded gRPC server.

## 🔍 Overview

This update provides a drop-in local usage experience where passing a local `.db` path to `MilvusClient` starts Milvus Lite automatically. The new implementation is written in pure Python, offering inspectable code and Python stack traces. It is intended for prototyping and local workloads; for large-scale production deployments, users are directed to Milvus Standalone, Milvus Distributed, or Zilliz Cloud.

## 🧩 How it works

The engine exposes the familiar `pymilvus` API through a local `.db` file or an embedded gRPC server, allowing code written against Milvus Lite to move to other Milvus tiers with minimal changes. The core architecture utilizes:
*   A local LSM-style storage engine with Write-Ahead Logging (WAL).
*   In-memory memtables and immutable Parquet segments.
*   Segment-level FAISS indexes.
*   Scalar filtering and BM25 full-text search.
*   A Milvus-compatible gRPC adapter.

Server mode is available for users requiring a long-running local process or multi-client development. This mode uses `pymilvus` protobuf definitions. Alternatively, users can bypass the Milvus protocol adapter by using the internal Python engine directly.

## ⚙️ Key details

The pure Python implementation supports a range of search and filtering capabilities, including:
*   Dense vector search.
*   Exact sparse inner-product search.
*   BM25 text search and hybrid search.
*   FAISS-backed vector indexes and `INVERTED` scalar indexes.
*   Milvus-style scalar and geometry filters, dynamic fields, JSON fields, array fields, partitions, aliases, iterators, and group-by search.
*   Named databases and embedded-engine collection snapshots.
*   Optional schema functions for BM25 and text embedding.

| Component | Detail |
| :--- | :--- |
| Core Dependencies | `pyarrow`, `numpy`, `faiss-cpu`, and `grpcio` are installed by default |
| Backend Integration | `pymilvus` is intentionally not a dependency; it installs Milvus Lite as its local backend |
| Compatibility | `.db` files from the original C++/CGo-based `milvus-lite` storage format are not compatible with this engine |
| Migration | Automatic migration is not available; data must be re-imported into a new database |

## 🚀 Availability

Milvus Lite requires Python 3.10 or newer and supports macOS, Linux, or Windows where the Python dependencies are available. Continuous integration tests cover Linux on Python 3.10–3.13, macOS on Python 3.12, and Windows on Python 3.10. Installation on other Windows/Python combinations depends on the availability of compatible wheels for dependencies such as `faiss-cpu` and `pyarrow`. To use server mode, install with `pip install -U "milvus-lite[server]"` or `pip install -U "pymilvus[milvus-lite]"`. Users with the original C++/CGo-based `milvus-lite` package installed should upgrade in a clean environment or reinstall it explicitly.

#Milvus #VectorDatabase #Python #AIInfrastructure

---

*Source: [milvus-io/milvus-lite](https://github.com/milvus-io/milvus-lite)*
