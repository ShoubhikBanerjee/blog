---
title: "NVIDIA Dynamo 1.8.0 Introduces Sidecar Deployment for Inference Engines"
slug: "nvidia-dynamo-1-8-0-introduces-sidecar-deployment-for-inference-engines"
description: "NVIDIA has released Dynamo 1.8.0, which introduces a sidecar deployment option that allows inference engines to run unmodified in their own containers alongside the Dynamo frontend."
date: 2026-12-19T12:07:39+05:30
tags: [NVIDIA, Dynamo, Kubernetes, Inference, gRPC, Rust]
categories: ["AI", "Machine Learning", "Software Engineering", "Cloud Computing"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/dynamo-crop-660x370.png"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Dynamo 1.8.0 Introduces Sidecar Deployment for Inference Engines

NVIDIA has released Dynamo 1.8.0, which introduces a sidecar deployment option that allows inference engines to run unmodified in their own containers alongside the Dynamo frontend.

## 🧩 How it works

In this deployment model, a Rust sidecar container runs within the same Kubernetes pod as the main application. The sidecar registers the inference engine with Dynamo and forwards requests over the engine’s public, versioned gRPC API. This approach moves request forwarding and token streaming away from the main container's Python interpreter, eliminating contention for the Python Global Interpreter Lock (GIL).

## ⚙️ Key details

* Compatibility: The sidecar uses a stable, semantically versioned gRPC interface, providing forward and backward compatibility that avoids the limitations of the in-process Python worker.
* Performance: By leveraging multithreaded Rust, the sidecar allows developers to scale cores independently. In AgentX benchmarks on NVIDIA GB200 NVL72, the sidecar delivered 20% more tokens than in-process Dynamo at high concurrencies.
* Operational Control: The architecture provides separate logs and health checks for the Dynamo worker and the inference engine, allowing operators to isolate debugging efforts.
* Flexibility: Teams can use existing engine images (such as vLLM, SGLang, or NVIDIA TensorRT-LLM) without adopting Dynamo-specific entry points or modifying the engine code.

## 🚀 Availability

NVIDIA Dynamo 1.8.0 is available now. The team has collaborated with vLLM, SGLang, and NVIDIA TensorRT-LLM groups to ensure support for public, versioned gRPC interfaces.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/rust-v-python.gif)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/full-epp-path.gif)

#NVIDIA #Dynamo #Kubernetes #Inference #gRPC #Rust

---

*Source: [Run Any Inference Engine in Its Own Container with a More Modular Dynamo | NVIDIA Technical Blog](https://developer.nvidia.com/blog/run-any-inference-engine-in-its-own-container-with-a-more-modular-dynamo/)*
