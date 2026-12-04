---
title: "NVIDIA Mokka and DSX Air Simulate AI Factory Stacks Without GPUs"
slug: "nvidia-mokka-and-dsx-air-simulate-ai-factory-stacks-without-gpus"
description: "NVIDIA has released Mokka, an open-source project that simulates GPU infrastructure on CPU nodes, and the DSX Air simulation platform, allowing teams to test and validate AI factory stacks before..."
date: 2026-12-04T22:07:22+05:30
tags: [NVIDIA, Kubernetes, DataCenter, DevOps, Infrastructure, Simulation]
categories: ["AI", "Data Center", "Cloud Infrastructure", "DevOps", "Hardware"]
image: "https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/nvidia-mokka-dsx-air-660x370.png"
author: "Shoubhik Banerjee"
draft: false
---

# NVIDIA Mokka and DSX Air Simulate AI Factory Stacks Without GPUs

NVIDIA has released Mokka, an open-source project that simulates GPU infrastructure on CPU nodes, and the DSX Air simulation platform, allowing teams to test and validate AI factory stacks before production deployment.

## 🧩 How It Works
Mokka simulates GPUs, SuperNICs, and switch fabrics on ordinary CPU nodes, enabling the Kubernetes software stack to be tested without NVIDIA hardware. It is not a GPU emulator and does not run CUDA kernels or move data. Instead, it simulates the interfaces between GPUs and higher-level software, allowing the stack to run unmodified and unaware of the simulation. Mokka serves these surfaces from a GPU profile, so the same software can run on a CPU node and react to simulated GPU state. The real, unmodified `nvidia-smi` can run on a CPU node and report four NVIDIA GB300 NVL72 Blackwell GPUs, representing one compute tray of a GB300 NVL72 rack, with matching NVLink topology and rack position.

The NVIDIA DSX Air platform logically simulates a complete AI factory ecosystem. It models NVIDIA Spectrum-X network topology, ecosystem software, and server images, controlled through a Python SDK or REST API. When both Mokka and DSX Air describe the same racks, schedulers see realistic placement distances.

## ⚙️ Key Details
Platform teams use these simulations to validate that GPUs are ready to run workloads before clusters are put into operation. The system tests various aspects of the infrastructure:

- **GPU Operator:** Validates installation against specific driver versions and GPU profiles.
- **NVLink Domain:** Ensures each node reports the NVLink domain that topology-aware scheduling depends on.
- **Xid 79 Errors:** Verifies that the correct GPU has been flagged on the correct node.
- **ResourceClaims:** Checks that resources allocate and release as expected.

Key components interact with the same files and libraries they use on real nodes:

| Component | Role in Simulation |
| :--- | :--- |
| NVIDIA device plugin, DRA driver, DCGM, node feature discovery, topograph | Interact with simulated GPU interfaces |
| Slurm through Slinky | Schedules workloads using realistic placement distances |
| NVSentinel | Monitors simulated infrastructure |
| DCGM, dcgm-exporter, Prometheus, Grafana | Run unmodified to test alerts and dashboards |

Teams can set a GPU to `lost`, `fallen_off_bus`, or `ecc_uncorrectable`, queue an Xid error, and verify that remediation controllers cordon, drain, or page appropriately. File-based, API-driven simulations can be checkpointed before destructive tests, shared by link, scaled through topology edits, and managed by CI.

## 💡 Why It Matters
AI factories bring together advanced data center infrastructure, but integrating every layer remains challenging. With Mokka running on the DSX Air platform, teams can:

- **Simulate before delivery:** Rehearse bring-up, validate configurations, and test failure handling.
- **Repeatable tests:** Define topology and GPU profiles in files, then use checkpoints to return to a known state after a test.
- **Shared environments:** Give colleagues, partners, and support engineers access to the same simulation to investigate the same configuration.
- **Larger test fleets:** Expand the simulated topology on CPU-backed infrastructure and compare GPU profiles (e.g., H100 and GB300) without reserving physical GPUs.
- **Training and fault testing:** Let engineers practice remediation, onboarding, and qualification workflows in an isolated environment.
- **Pipeline automation:** Create a simulation, install the stack, inject faults, and tear it down through APIs as part of a CI workflow.

![figure](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/nvidia-mokka-dsx-air-1024x576-png.webp)

#NVIDIA #Kubernetes #DataCenter #DevOps #Infrastructure #Simulation

---

*Source: [How to Validate an AI Factory Software Stack Ahead of Hardware Delivery | NVIDIA Technical Blog](https://developer.nvidia.com/blog/how-to-validate-an-ai-factory-software-stack-ahead-of-hardware-delivery/)*
