---
title: "Pure Go Bindings for LanceDB Enable CGO-Free Development"
slug: "pure-go-bindings-for-lancedb-enable-cgo-free-development"
description: "Pure Go bindings for LanceDB are now available, allowing developers to interact with the database without requiring a Rust toolchain, C compiler, or `CGO_ENABLED=1` builds. The SDK loads the..."
date: 2027-01-01T18:07:03+05:30
tags: [LanceDB, Go, VectorDatabase, CGO, ApacheArrow]
categories: ["AI", "Databases", "Developer Tools", "Cloud Infrastructure", "Programming Languages"]
image: "https://avatars.githubusercontent.com/u/108903835?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Pure Go Bindings for LanceDB Enable CGO-Free Development

Pure Go bindings for LanceDB are now available, allowing developers to interact with the database without requiring a Rust toolchain, C compiler, or `CGO_ENABLED=1` builds. The SDK loads the published `lancedb-c` shared library at runtime, ensuring that no source build occurs on the consumer machine.

## 🔍 Overview
The new bindings support Go 1.21 or newer and utilize Apache Arrow Go v17 types. By design, the SDK operates with `CGO_ENABLED=0`, making it suitable for environments where compiling C code is restricted or undesirable. The native library for the running target is delivered as a compiled-in companion module from `go.lancedb.io/lancedb-go/artifacts/<target>`, which the root module requires.

## 🧩 How it works
The first connection verifies and extracts the native library payload into a private per-user cache. This extraction happens during module resolution, meaning the SDK works offline once `go get` has resolved the modules and no further downloads occur at runtime. For offline images or CI environments, a helper command can pre-seed this cache using the same tag as the main module.

*   **Module Loading:** The native library is a compiled-in companion module.
*   **Cache Management:** Payloads are extracted to a private per-user cache.
*   **Offline Capability:** No runtime downloads after initial module resolution.
*   **Version Matching:** The runtime version must match the C header the module was built against.

## ⚙️ Key details
The published interfaces preserve the exact shapes from v0.1.2. Specifically, `IQueryBuilder.Execute()` returns `([]arrow.Record, error)` and `IVectorQueryBuilder.Execute()` maintains that signature. Additive query controls are exposed through companion interfaces with separate receivers to accommodate Go's lack of return-type overloading. These include `contracts.ITableVectorQuery`, `ITableIndexManagement`, `ITableMergeInsert`, `ITableOptimize`, `ITableUpdateExpr`, `ITableTimeTravel`, `ITableSchemaEvolve`, and `ITablePrewarmIndex`.

Arrow IPC serves as the boundary for schemas, input records, and query results. Input batches are sent in a single write, while query results are preserved for slice APIs and concatenated for context/single-record APIs. The connection options retain the published v0.1.2 shape, with `ConnectWithStorageOptions` available for additional flat option maps. For AWS integration, `aws_profile` selects a named profile for embedded S3 and DynamoDB commit handlers, while `aws_region` overrides environment and profile settings.

## 🚀 Availability
The bindings support the following platforms:

*   Linux amd64/arm64 (requires glibc 2.35 or newer)
*   Windows amd64/arm64
*   macOS Apple Silicon

Intel macOS is not supported. On Linux, if the loader reports missing `GLIBC_2.35`, a distribution with glibc 2.35 or later, such as Ubuntu 22.04 or newer, is required.

#LanceDB #Go #VectorDatabase #CGO #ApacheArrow

---

*Source: [lancedb/lancedb-go](https://github.com/lancedb/lancedb-go)*
