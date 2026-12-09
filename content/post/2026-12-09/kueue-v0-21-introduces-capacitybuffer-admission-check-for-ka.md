---
title: "Kueue v0.21 introduces CapacityBuffer admission check for Karpenter"
slug: "kueue-v0-21-introduces-capacitybuffer-admission-check-for-karpenter"
description: "Kueue v0.21 introduces the CapacityBuffer admission check, an alpha feature designed to coordinate capacity provisioning with Karpenter."
date: 2026-12-09T12:07:43+05:30
tags: [Kueue, Karpenter, Kubernetes, CloudNative]
categories: ["AI", "Cloud Computing", "Kubernetes", "Infrastructure"]
author: "Shoubhik Banerjee"
draft: false
---

# Kueue v0.21 introduces CapacityBuffer admission check for Karpenter

Kueue v0.21 introduces the CapacityBuffer admission check, an alpha feature designed to coordinate capacity provisioning with Karpenter.

## 🔍 Overview
Quota defines resource budgets for teams, such as CPU or GPU limits, regardless of currently available nodes. Previously, Karpenter lacked a way for Kueue to wait for capacity to be provisioned, unlike Cluster Autoscaler which utilizes the ProvisioningRequest admission check. The CapacityBuffer feature fills this gap for Karpenter.

## 🧩 How it works
- Kueue reserves quota for a workload.
- Kueue creates a CapacityBuffer for the workload's Pods.
- Karpenter detects the buffer and attempts to make room by adding nodes if necessary.
- Once Karpenter reports that the buffer has sufficient room, Kueue admits the workload.
- Upon admission, the job starts and Kueue deletes the workload's CapacityBuffer.
- If capacity is not provided within a configured timeout, Kueue releases the quota and returns the workload to the queue.

## ⚙️ Key details
- The feature is documented in KEP-5133.
- The `timeoutSeconds` parameter is optional; if unset, Kueue waits indefinitely.
- CapacityBuffer admission check is currently in alpha and has documented limitations.

## 🚀 Availability
- Kueue v0.21 or later with alpha APIs installed and `CapacityBufferACC` feature gate enabled.
- Karpenter v1.14 or later with the alpha `CapacityBuffer` feature gate enabled.

#Kueue #Karpenter #Kubernetes #CloudNative

---

*Source: [Kueue Now Works with Karpenter: Capacity-Aware Admission with CapacityBuffers](https://kubernetes.io/blog/2026/12/08/kueue-karpenter-capacitybuffers/)*
