---
title: "Linux PSI Reveals CPU Waiting on Kubernetes Nodes"
slug: "linux-psi-reveals-cpu-waiting-on-kubernetes-nodes"
description: "I work on latency‑sensitive AI inference services, where understanding why requests slow down matters. CPU utilization is one of the first things I check, but it doesn't tell me whether workloads are..."
date: 2026-12-02T18:13:21+05:30
tags: [Kubernetes, LinuxPSI, CPUPerformance, AIInference]
categories: ["AI", "Cloud Computing", "DevOps", "Artificial Intelligence", "Performance Engineering"]
author: "Shoubhik Banerjee"
draft: false
---

# Linux PSI Reveals CPU Waiting on Kubernetes Nodes

I work on latency‑sensitive AI inference services, where understanding why requests slow down matters. CPU utilization is one of the first things I check, but it doesn't tell me whether workloads are waiting for CPU time. That distinction led me to Linux Pressure Stall Information (PSI).

## 🔍 Overview
- CPU utilization alone cannot reveal waiting tasks.
- PSI measures the fraction of time at least one task is ready but waiting for CPU.
- Kubernetes exposes PSI metrics via the kubelet; metrics are stable from Kubernetes v1.36.

## 🧩 How PSI Works
- The kernel reports three averages: avg10, avg60, avg300 (last 10, 60, 300 seconds).
- avg10 reacts quickly to workload changes; an avg10 of 25 % means at least one task waited about a quarter of the time over the past 10 seconds.
- PSI values are expressed as percentages of time.

## ⚙️ Test Setup
- Used a kind cluster on a machine with four CPUs.
- Worker node was limited to two CPUs; control plane used the other two, eliminating competition.
- Workload: a small pod running busy loops; each loop keeps one CPU fully busy when scheduled.
- Procedure: after starting a run, wait 60 seconds to settle, then read node CPU pressure 12 times, 10 seconds apart.

## 📊 Results
| Run | Pods / Loops | CPU Utilization | CPU Pressure |
|----|--------------|----------------|--------------|
| A | 1 pod, 2 loops (2 tasks) | 2001 m (both CPUs busy) | 0.33 % |
| B | 3 pods, 6 loops (6 tasks) | 2001 m (both CPUs busy) | 99.63 % |
- In Run A, each loop had its own CPU; the loops rarely waited, reflected by low pressure.
- In Run B, six loops competed for two CPUs; although utilization stayed at 2001 m, pressure rose to 99.63 %, showing almost constant waiting.

## 💡 Why It Matters
- PSI reveals hidden contention that CPU utilization masks.
- For latency‑sensitive AI inference, high CPU pressure signals potential request slow‑downs even when utilization looks full.
- Kubernetes users can monitor PSI directly from the kubelet to diagnose and mitigate CPU‑waiting bottlenecks.

#Kubernetes #LinuxPSI #CPUPerformance #AIInference

---

*Source: [Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention](https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/)*
