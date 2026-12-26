---
title: "lmcpp: Rust integration for llama.cpp’s server with multi‑platform toolchain"
slug: "lmcpp-rust-integration-for-llama-cpps-server-with-multiplatform-toolchain"
description: "The lmcpp project brings llama.cpp’s llama-server to Rust, adding an automated toolchain, cross‑platform support, and a low‑level HTTP‑compatible API."
date: 2026-12-26T12:08:43+05:30
tags: [lmcpp, llamacpp, Rust, AI, LLM]
categories: ["AI", "Machine Learning", "Open Source Software", "Rust Programming", "Artificial Intelligence"]
image: "https://avatars.githubusercontent.com/u/47464908?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# lmcpp: Rust integration for llama.cpp’s server with multi‑platform toolchain

The lmcpp project brings llama.cpp’s llama-server to Rust, adding an automated toolchain, cross‑platform support, and a low‑level HTTP‑compatible API.

## 🔍 Overview
- lmcpp – llama.cpp’s llama-server for Rust
- New goal: be the best Llama.cpp integration possible
- Repo sticks to barebones and low‑level LLM implementation details

## 🛠️ Key Features
- **Automated Toolchain** – Downloads, builds, and manages the llama.cpp toolchain with `LmcppToolChain`.
- **Supported Platforms** – Linux, macOS, and Windows with CPU, CUDA, and Metal support.
- **Multiple Versions** – Each release tag and backend is cached separately, allowing installation of multiple versions of `llama.cpp`.
- **UDS IPC** – Integrates with llama-server’s Unix‑domain‑socket client on Linux, macOS, and Windows.
- **Fast!** – Claims to be faster than HTTP; measurable advantage is uncertain.
- **Server Args** – All `llama-server` arguments implemented by `ServerArgs`.
- **Good Docs** – Every parameter was researched to improve upon the original `llama-server` documentation.
- **Internal helper for server health**.

## ⚙️ Endpoints
| Method | Path | Function | Request Type | Response Type |
|--------|------|----------|--------------|---------------|
| POST | /completion | `completion()` | `CompletionRequest` | `CompletionResponse` |
| POST | /completion | `completions()` | `CompletionRequest` | `Vec<CompletionResponse>` |
| POST | /infill | `infill()` | `InfillRequest` | `CompletionResponse` |
| POST | /embeddings | `embeddings()` | `EmbeddingsRequest` | `EmbeddingsResponse` |
| POST | /tokenize | `tokenize()` | `TokenizeRequest` | `TokenizeResponse` |
| POST | /detokenize | `detokenize()` | `DetokenizeRequest` | `DetokenizeResponse` |
| POST | /apply-template | `apply_template()` | `serde_json::Value` | `String` |
| GET | /props | `props()` | – | `PropsResponse` |
| GET | /lora-adapters | `lora_adapters()` | – | `LoadedLoraAdapter` |
| POST | /lora-adapters | `set_lora_adapters()` | `LoraAdapter` | – |
| GET | /metrics | `metrics()` | – | `MetricsResponse` |

## 🚀 CLI Tools
- `lmcpp-toolchain-cli` – Manage the llama.cpp toolchain: download, build, cache.
- `lmcpp-server-cli` – Start, stop, and list servers.

## 💡 Motivation
- The author moved cross country and took a long time off.
- Supporting local *and* cloud models exploded complexity.
- Goals of `llm_client` and most users did not overlap; most users just want an OpenAI‑compatible endpoint, not a new DSL for AI agents or low‑level workflow builders.
- Decision was made to narrow scope, start fresh, and focus on the best Llama.cpp integration.


#lmcpp #llama.cpp #Rust #AI #LLM

---

*Source: [ShelbyJenkins/llm_client](https://github.com/ShelbyJenkins/llm_client)*
