---
title: "NVIDIA Updates Data Processing Reference Architecture for GPU Bandwidth"
slug: "nvidia-updates-data-processing-reference-architecture-for-gpu-bandwidth"
description: "NVIDIA has updated its reference architecture for data processing, combining Vera RTX PRO Servers with BlueField‑4 DPUs and Spectrum‑X Ethernet to eliminate storage‑to‑GPU bandwidth bottlenecks and..."
date: 2026-12-02T18:13:21+05:30
tags: [NVIDIA, DataProcessing, GPU, HighPerformanceStorage, SpectrumX]
categories: ["AI", "Machine Learning", "Data Engineering", "High Performance Computing", "AI Infrastructure"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/data-processing-660x370.png"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Updates Data Processing Reference Architecture for GPU Bandwidth

NVIDIA has updated its reference architecture for data processing, combining Vera RTX PRO Servers with BlueField‑4 DPUs and Spectrum‑X Ethernet to eliminate storage‑to‑GPU bandwidth bottlenecks and enable high‑throughput, low‑latency analytics at scale.

## 🔍 Overview
- Proprietary data distributed across enterprise applications, databases, and data lakehouses powers every retrieval, query, and prediction an agent makes.
- Faster compute is only helpful if the broader system keeps up, especially the storage systems, and today’s deployments leave significant performance on the table.
- Database workloads ran on general‑purpose x86 CPUs, lacking the memory bandwidth and energy efficiency that agent‑driven data processing demands.
- Storage came from Fibre Channel‑attached storage built for transactional workloads, unable to deliver the bandwidth needed to feed data‑intensive processing at scale.
- As data aged, it moved into data lakes designed for archival speeds, keeping it accessible at a lower cost.

## 🧩 Architecture
The NVIDIA Reference Architecture for Data Processing is built around NVIDIA Vera RTX PRO Servers.

- Each Vera RTX PRO Server contains **one BlueField‑4 DPU** and **eight NVIDIA RTX PRO 6000 Blackwell GPUs**.
- The BlueField‑4 DPU provides **up to 800 Gb/s**, giving each GPU **100 Gb/s (12.5 GB/s)**.
- Scan‑intensive workloads require **at least 35 GB/s per GPU** from storage.
- All storage and compute traffic is routed over the **scale‑out (east‑west) network** using multiple **ConnectX SuperNICs**.
- ConnectX SuperNICs deliver **up to 400 Gb/s (50 GB/s)** to each GPU over **Spectrum‑X Ethernet**.
- Spectrum‑X Ethernet transports compute and storage traffic on the same high‑performance scale‑out network, enabling servers to read from shared storage and exchange data during read‑intensive and shuffle‑heavy workloads.

![NVIDIA Reference Architecture for Data Processing diagram](https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/data-processing-1024x576-png.webp)

## ⚙️ Key Details
| Component | Specification | Purpose |
|---|---|---|
| BlueField‑4 DPU | 800 Gb/s | Transfers data to GPUs |
| Per GPU throughput (BlueField‑4) | 100 Gb/s | Supports GPU data feed |
| Required bandwidth for full performance | ≥35 GB/s per GPU | Needed for scan‑intensive workloads |
| ConnectX SuperNICs | 400 Gb/s per GPU | Provides high‑bandwidth scale‑out traffic |
| Spectrum‑X Ethernet | Up to 40% higher throughput, low latency, resiliency | Enables efficient compute‑storage communication |

## 🚀 Performance
- Traditional deployments use a **scale‑in (north‑south) network** that connects storage to compute via BlueField‑4 DPUs. This bottleneck is insufficient for GPU‑centric workloads.
- The new architecture routes **both storage and compute traffic over the scale‑out network**, delivering sufficient bandwidth for **scan‑heavy and shuffle‑heavy data processing**.
- Spectrum‑X Ethernet delivers **up to 40% higher throughput** in large clusters, with consistently low latency and enhanced troubleshooting during network failures.

## 💡 Why It Matters
- High‑performance storage is fundamental to accelerated data processing across **SQL analytics, distributed ETL, vector search, and geospatial analytics**.
- Where supported, **RDMA** and **NVIDIA GPUDirect Storage** move data directly between remote storage and GPU memory through ConnectX SuperNICs, reducing CPU overhead.
- CUDA‑X libraries such as cuFile and cuObject facilitate processing on GPU‑direct data streams.

![BlueField‑4 DPU](https://developer-blogs.nvidia.com/wp-content/uploads/2026/07/Bluefield-4-660x370.jpg)
![NVIDIA Vera RTX PRO Server](https://developer-blogs.nvidia.com/wp-content/uploads/2026/08/nvidia-vera-e1787349682277-658x370.webp)


![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/data-processing-1024x576-png.webp)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/07/Bluefield-4-660x370.jpg)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/08/nvidia-vera-e1787349682277-658x370.webp)

#NVIDIA #DataProcessing #GPU #HighPerformanceStorage #SpectrumX

---

*Source: [Scaling Data Processing for Agentic Workloads with NVIDIA Reference Architecture | NVIDIA Technical Blog](https://developer.nvidia.com/blog/scaling-data-processing-for-agentic-workloads-with-nvidia-reference-architecture/)*
