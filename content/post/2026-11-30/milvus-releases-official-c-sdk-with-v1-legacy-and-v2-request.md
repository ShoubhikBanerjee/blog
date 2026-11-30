---
title: "Milvus releases official C# SDK with V1 legacy and V2 request/response API"
slug: "milvus-releases-official-c-sdk-with-v1-legacy-and-v2-request-response-api"
description: "Milvus has published an official C# SDK, offering a legacy V1 client and a new V2 client that aligns with the Java, C++, and Rust V2 SDKs."
date: 2026-11-30T22:10:31+05:30
tags: [Milvus, CSharp, SDK]
categories: ["AI", "Vector Databases", "Artificial Intelligence", "Software Development"]
image: "https://avatars.githubusercontent.com/u/51735404?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Milvus releases official C# SDK with V1 legacy and V2 request/response API

Milvus has published an official C# SDK, offering a legacy V1 client and a new V2 client that aligns with the Java, C++, and Rust V2 SDKs.

## 📦 Overview
- **V2** – `Milvus.Client.V2` (`Milvus.Client.V2.dll`): current client, request/response DTO API aligned with Java/C++/Rust V2 SDKs.
- **V1** – `Milvus.Client` (`Milvus.Client.dll`): legacy client, maintained for compatibility.
- New applications should use `MilvusClientV2`; the legacy `MilvusClient` remains in maintenance mode.

## 🔢 Recommended SDK Versions
| Milvus version | Recommended SDK version |
|:---:|:---:|
| 2.2.x | `v2.2.2` (V1) |
| 2.3.x | `release/2.3` branch (V1) |
| 2.6.x | `v2.6.2` (V2) |
| 3.0.x | `v3.0.1` (V2) |

## 🛠️ Getting Started
- Install the `Milvus.Client.V2` NuGet package.
- Run the quick‑start tutorial (covers collection creation, insertion, loading, search, and cleanup):
  ```bash
  dotnet run --project tutorial/1_quickstart
  ```
- On Linux, start a disposable Milvus server and run all tutorials with:
  ```bash
  ./scripts/run_tutorials.sh
  ```
- Example projects are under `examples/v2`; run an example by name:
  ```bash
  dotnet run --project examples/v2 -- SimpleExample
  ```
- Each example connects to Milvus (default `localhost:19530`), exercises a feature, and cleans up resources.

## 🚀 New V2 Features (release notes)
- **v3.0.1** – V2 telemetry, global‑cluster failover, running requests, parity fixes.
- **v3.0.0** – V2 snapshots, RLS, external collections, function chains, search aggregation.
- **v2.6.2** – V2 parity backports, `ConsistencyLevel.Bounded`, reflection‑free JSON.
- **v2.6.1** – V2 parity, embedding‑list iterator search, `MetricType` rename.
- **v2.6.0** – First stable release of `Milvus.Client.V2`.

## ⚙️ Compatibility & Requirements
- **V2** targets .NET 8.
- **V1** targets .NET Core 2.1+ and .NET Framework 4.6.1+.
- Both clients are distributed via the NuGet package manager.
- The V2 client logs through `Microsoft.Extensions.Logging`.
- Common connection issues:
  - `connection refused` – start Milvus or set `MILVUS_URI` to a reachable endpoint.
  - `unauthenticated` / `permission denied` – set `MILVUS_TOKEN` to a valid API key or `username:password` credential.

## 📚 Resources
- Tutorials are under the `tutorial` directory with prerequisites, configuration, run commands, expected output, and troubleshooting guidance.
- Additional V1 and V2 examples are in the `examples` folder.
- The SDK source includes scripts for Linux disposable server startup.


#Milvus #CSharp #SDK

---

*Source: [milvus-io/milvus-sdk-csharp](https://github.com/milvus-io/milvus-sdk-csharp)*
