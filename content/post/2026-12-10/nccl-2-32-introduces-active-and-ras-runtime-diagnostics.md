---
title: "NCCL 2.32 Introduces Active and RAS Runtime Diagnostics"
slug: "nccl-2-32-introduces-active-and-ras-runtime-diagnostics"
description: "The NVIDIA Collective Communication Library (NCCL) 2.32 release introduces new runtime diagnostics capabilities, including Active Diagnostics and RAS Diagnostics. These tools are designed to identify..."
date: 2026-12-10T12:07:44+05:30
tags: [NCCL, NVIDIA, MultiGPU, Diagnostics, HighPerformanceComputing]
categories: ["AI", "Deep Learning", "High-Performance Computing", "System Architecture"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/nccl-runtime-diagnostics-660x370.png"
author: "Shoubhik Banerjee"
draft: false
---

# NCCL 2.32 Introduces Active and RAS Runtime Diagnostics

The NVIDIA Collective Communication Library (NCCL) 2.32 release introduces new runtime diagnostics capabilities, including Active Diagnostics and RAS Diagnostics. These tools are designed to identify underlying hardware or configuration issues in multi-GPU and multi-node environments that typically cause hangs, data corruption, or failed collectives.

## 🔍 Overview
NCCL implements multi-GPU and multi-node communication primitives optimized for NVIDIA GPUs and networking. As a high layer of the communication stack, it connects every NVIDIA GPU and stresses the entire compute fabric. While fixing errors originating below NCCL (such as a down NVLink, network issues, or missing Fabric Manager service) or above it (such as data loader bottlenecks, container startup issues, or application bugs) is often straightforward, identifying which nodes have an issue and the exact cause has rarely been the easy part.

## 🧩 How it Works
The new diagnostics framework was shipped in the NCCL 2.31 release. In NCCL 2.32, two categories of diagnostics are available:

*   **Active Diagnostics:** These run synchronously during communicator initialization when `NCCL_RUN_DIAGNOSTICS=1` is set. Because they occur before any NCCL traffic, a reported failure typically points to the system itself (GPU, interconnect, driver, or configuration) rather than the application.
*   **RAS Diagnostics:** These run asynchronously inside the RAS subsystem, which is present by default in every NCCL process. Enabled with `NCCL_RUN_RAS_DIAGNOSTICS=1` or queried on-demand via `ncclras -D`, they compare inventory and configuration across ranks without touching the job’s data path.

Both categories are built-in, require no dependencies, and are informational only. A flagged condition never aborts communicator creation. Results are tagged `[OK]` when no issues are found and `[INFO]` when something warrants inspection.

## ⚙️ Key Details
The diagnostic checks cover several areas of the system configuration and hardware state:

*   **Bandwidth validation:** Uses `ib_write_bw` to cover same-NIC and cross-NIC paths, utilizing main and GPU memory where supported.
*   **PCIe configuration:** Checks Access Control Services (ACS), Address Translation Services (ATS), and I/O Memory Management Unit (IOMMU) settings.
*   **Error collection:** Collects GPU Xid and NVSwitch SXid errors with host attribution and predefined remediation categories (requires privileged access to the kernel log).
*   **Driver consistency:** Verifies NVIDIA driver version consistency across ranks.
*   **NVLink status:** Checks NVLink link-count and link-speed consistency, extending the operational-state check from version 2.31.
*   **Transport path detection:** Reports which kinds of paths NCCL uses between GPUs (NVLink, PCIe, chip-to-chip, or network) and which ranks use each, helping to spot silent fallbacks from NVLink to PCIe.

| Diagnostic Type | Execution | Enablement Method | Data Path Impact |
| :--- | :--- | :--- | :--- |
| Active | Synchronous during initialization | `NCCL_RUN_DIAGNOSTICS=1` | Occurs before traffic |
| RAS | Asynchronous in subsystem | `NCCL_RUN_RAS_DIAGNOSTICS=1` or `ncclras -D` | None |

## 💡 Why it Matters
Choosing between the two depends on the troubleshooting scenario. Active diagnostics are suitable when you suspect a specific node and are willing to spend a few seconds during initialization to prove or disprove an issue. RAS diagnostics are better when the job is already running or when the question is identifying which of many nodes is different; they add no cost to the data path and answer job-scale consistency questions in one command. Both are documented in the NCCL user guide under Troubleshooting > Diagnostics and Troubleshooting > RAS Diagnostics.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/nccl-runtime-diagnostics-1024x576-png.webp)

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2025/07/NVIDIA-NCCL-technical-blog-png.webp)

#NCCL #NVIDIA #MultiGPU #Diagnostics #HighPerformanceComputing

---

*Source: [Solve NCCL Communication Issues Faster with Runtime Diagnostics | NVIDIA Technical Blog](https://developer.nvidia.com/blog/solve-nccl-communication-issues-faster-with-runtime-diagnostics/)*
