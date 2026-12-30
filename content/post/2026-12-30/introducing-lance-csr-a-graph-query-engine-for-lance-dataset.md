---
title: "Introducing lance-csr: A Graph Query Engine for Lance Datasets and Arrow Tables"
slug: "introducing-lance-csr-a-graph-query-engine-for-lance-datasets-and-arrow-tables"
description: "lance-csr is a new graph query engine built for Lance datasets and Arrow tables, serving as a fork of lance-graph and a research test bed to explore how far Apache DataFusion's execution engine can..."
date: 2026-12-30T18:08:12+05:30
tags: [Rust, ApacheDataFusion, GraphDatabase, Python, Nodejs]
categories: ["AI", "Data Engineering", "Databases", "Software Development"]
image: "https://avatars.githubusercontent.com/u/201760511?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Introducing lance-csr: A Graph Query Engine for Lance Datasets and Arrow Tables

lance-csr is a new graph query engine built for Lance datasets and Arrow tables, serving as a fork of lance-graph and a research test bed to explore how far Apache DataFusion's execution engine can go in powering fast multi-hop graph traversal. Built in Rust on Apache DataFusion, it ships with Python and Node.js bindings.

## 🔍 Overview
- Acts as a graph query engine for Lance datasets and Arrow tables.
- Supports a read-only subset of openCypher and read-only SQL queries.
- Runs graph queries inside your process on a single machine with no server to operate.
- Traverses Lance datasets—which store media, vectors, and structured columns—without copying data into a separate graph database.
- Distributed execution across multiple machines is out of scope.

## 🧩 How it works
- Uses Compressed Sparse Row (CSR), a compact adjacency format from the sparse-matrix literature.
- Each node's neighbours sit in one contiguous slice of an array, with a second array of offsets indicating where each slice starts.
- Enables the engine to find a node's neighbours via a simple array lookup.
- Builds the CSR structure directly over existing relationship tables.
- Set `use_csr=True` to let eligible hops use the index, while hops with string or uint64 endpoints or inline property maps fall back to joins.
- Set `persist_csr=True` on Lance datasets to reuse the index across restarts.

## ⚙️ Key details
- **CypherEngine & SqlEngine**: Read each dataset lazily at a pinned version, and can return Arrow batches with `execute_batches()` in Python.
- **Query Capabilities**: Supports `OPTIONAL MATCH`, variable-length paths, `shortestPath`, comprehensions, and `$parameters`. `WRITE` clauses and `CALL` are unsupported.
- **Data Types**: Uses integer node IDs and relationship endpoints (signed integers up to `int64`, or unsigned up to `uint32`).
- **Integration**: Combine graph traversal with vector similarity filtering or reranking over the same data, or export graphs/subgraphs to run local algorithms with icebug and write scores back.
- **Namespaces**: Point `DirNamespace` at a local or object-store directory to open Lance datasets by name.

## 🚀 Availability
- **Python**: Install in a `uv project` with Python 3.12 or later (`uv` installs PyArrow automatically). Prebuilt wheels cover Linux x86-64 and aarch64 (glibc 2.28+), Apple Silicon (macOS 11+), and native Windows x86-64 (x86-64 wheels require AVX2; building the crate requires `protoc`).
- **Node.js**: Install via `npm install lance-csr apache-arrow@21` using Node.js 22 or later. Prebuilt binaries cover Linux x86-64 and aarch64 (glibc 2.28+) and Apple Silicon (macOS 11+), with x86-64 requiring AVX2.

#Rust #ApacheDataFusion #GraphDatabase #Python #Nodejs

---

*Source: [hyperdimensionalcomputingai/lance-csr](https://github.com/hyperdimensionalcomputingai/lance-csr)*
