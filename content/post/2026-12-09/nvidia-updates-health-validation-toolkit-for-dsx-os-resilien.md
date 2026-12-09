---
title: "NVIDIA Updates Health Validation Toolkit for DSX OS Resilience Monitoring"
slug: "nvidia-updates-health-validation-toolkit-for-dsx-os-resilience-monitoring"
description: "NVIDIA has updated Health Validation to support the health and resilience capabilities of NVIDIA DSX OS, the operating layer within the broader NVIDIA DSX AI factory platform portfolio. This update..."
date: 2026-12-09T22:09:01+05:30
tags: [NVIDIA, DSXOS, AIInfrastructure, HealthValidation, GPUMonitoring]
categories: ["AI", "AI Infrastructure", "System Monitoring", "High-Performance Computing", "Software Development"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/ai-factory-health-monitoring-1-660x370.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Updates Health Validation Toolkit for DSX OS Resilience Monitoring

NVIDIA has updated Health Validation to support the health and resilience capabilities of NVIDIA DSX OS, the operating layer within the broader NVIDIA DSX AI factory platform portfolio. This update enables AI labs and cluster operators to evaluate node status using a reference toolkit command-line interface (CLI).

## 🔍 Overview
The toolkit passively evaluates one node’s reported GPU and CPU state, NVIDIA NVLink status, and journal-recorded Xid errors and mlx5 remote direct memory access (RDMA) link outages. It is built on source commit 0ed4778, an unreleased main snapshot of the dsx-ai-factory/health-validation GitHub repo.

## 🧩 How it works
*   **Data Collection**: AI labs and cluster operators use the reference toolkit CLI to collect measurements through sensors and evaluate a node.
*   **Developer Mapping**: Developers at cloud providers and infrastructure software companies can map data from their existing collectors to the catalog’s measurement types and use the catalog library directly.
*   **Verdict Reporting**: For a run that produced a verdict, the CLI returns 0 for PASS, INFO, or WARNING, and 1 for CRITICAL or UNKNOWN. Exit 2 indicates that the CLI could not produce a verdict. A valid verdict can report a collection failure.

## ⚙️ Key details
The following table outlines the system requirements and supported hardware identified in the NVIDIA Health Validation README.

| Component | Requirement / Status |
| :--- | :--- |
| **Hardware** | Linux GPU node with NVIDIA Grace Blackwell Superchips (e.g., NVIDIA GB200 NVL72 system) |
| **GPU Support** | GB200 support is validated; GB300 support is experimental |
| **Software Stack** | NVIDIA driver, NVIDIA Management Library (NVML), and Linux sysfs for CPU collection |
| **DCGM** | NVIDIA Data Center GPU Manager (DCGM) 4 (libdcgm.so.4) and a running DCGM hostengine (nv-hostengine) for default GPU checks |
| **Containerization** | Docker configured with the NVIDIA Container Toolkit to expose all node GPUs |
| **Logging** | Readable systemd journal (journalctl from systemd 236 or later) and its shared-library dependencies |
| **Build Tools** | Git, Bash 4 or later, Bazelisk installed as bazel on PATH, and jq 1.6 or later |

Full-node GPU checks require visibility of all GPUs they assess; exposing only a subset can produce a misleading comparison. The host and container need compatible GNU C Library (glibc) binary interfaces. Bazelisk uses the checkout’s pinned Bazel 9.2.0; the build downloads its toolchains and dependencies. Developers check out the exact snapshot and build a Linux arm64 container image locally, which is loaded as `health-validation:latest`. This snapshot build reports a development version. The image supplies the journal and DCGM library mounts and host network/PID access needed by the checks.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/nvidia-health-validation-workflow.webp)

#NVIDIA #DSXOS #AIInfrastructure #HealthValidation #GPUMonitoring

---

*Source: [Evaluating GPU Node Health in AI Factories with NVIDIA Health Validation | NVIDIA Technical Blog](https://developer.nvidia.com/blog/evaluating-gpu-node-health-in-ai-factories-with-nvidia-health-validation/)*
