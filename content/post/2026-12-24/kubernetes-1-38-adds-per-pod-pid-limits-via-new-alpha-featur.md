---
title: "Kubernetes 1.38 Adds Per-Pod PID Limits via New Alpha Feature"
slug: "kubernetes-1-38-adds-per-pod-pid-limits-via-new-alpha-feature"
description: "Kubernetes v1.38 introduces an Alpha feature that allows individual Pods to set their own process ID (PID) limits. This capability builds upon the node-level PID limiting available since Kubernetes..."
date: 2026-12-24T22:10:46+05:30
tags: [Kubernetes, CloudNative, DevOps, Security, Linux]
categories: ["AI", "Cloud Computing", "DevOps", "Linux Administration", "Security"]
author: "Shoubhik Banerjee"
draft: false
---

# Kubernetes 1.38 Adds Per-Pod PID Limits via New Alpha Feature

Kubernetes v1.38 introduces an Alpha feature that allows individual Pods to set their own process ID (PID) limits. This capability builds upon the node-level PID limiting available since Kubernetes 1.14, addressing a gap where cluster operators and application developers previously lacked the granularity to manage diverse workloads effectively.

## 🔍 Overview
Since Kubernetes 1.14, cluster administrators could set a per-pod PID budget using the kubelet's `podPidsLimit` configuration. This node-level cap protected systems from runaway processes and fork bombs. However, it applied equally to every Pod on the node, creating a tradeoff for administrators:
*   Raising the limit to accommodate infrastructure Pods (such as monitoring agents or log collectors) relaxed containment for untrusted workloads.
*   Lowering the limit to contain untrusted workloads (such as AI agent sandboxes) could starve legitimate infrastructure Pods of necessary resources.

The new PerPodPIDLimit feature resolves this by allowing PID limits to be set directly on a Pod using `spec.resources.limits.pids`.

## 🧩 How it works
When the PerPodPIDLimit feature gate is enabled, the kubelet enforces the lower of two limits: the Pod's requested limit and the node's `podPidsLimit`. 
*   A Pod can restrict its PID budget further but cannot exceed the node administrator's ceiling.
*   If `limits.pids` is higher than the node limit, the kubelet caps the effective limit at the node level and emits a `PIDLimitCapped` warning event on the Pod.
*   If the node's `podPidsLimit` is -1 (no node-level cap), the Pod's limit is applied directly.
*   Pods that do not set `limits.pids` retain the existing node-level behavior.

Key technical constraints for this feature include:
*   `pids` is a limit-only resource; `spec.resources.requests.pids` is rejected by the API server.
*   The limit is set at the Pod level only; container-level resources are rejected.
*   All containers within a Pod share the same PID pool.
*   The PID limit does not affect the Pod's Quality of Service (QoS) class, which is still derived from CPU and memory.
*   The scheduler does not use `limits.pids` in bin-packing decisions; PID limits do not consume schedulable capacity.
*   `limits.pids` is immutable on resize for running Pods, though other resources like CPU and memory can still be resized.
*   The feature is compatible with `hostPID: true`, enforcing the cgroup limit independently of the PID namespace.

## ⚙️ Key details
The feature integrates with the Node Declared Features framework. When enabled, the kubelet declares `PerPodPIDLimit` in `node.status.declaredFeatures`. The scheduler then places Pods that set `limits.pids` only on nodes that support it, preventing scheduling to nodes where the kubelet would reject the Pod.

## 🚀 Availability
This feature is available in Kubernetes v1.38 behind the Alpha PerPodPIDLimit feature gate. Specific requirements for enabling and using the feature are:

| Requirement | Detail |
| :--- | :--- |
| Feature Gate | Must be enabled on both the kube-apiserver and the kubelet. |
| Operating System | Node must run Linux with cgroup v2. |
| cgroup v1 | Kubelet rejects Pods that set `limits.pids` at admission. |
| Windows Nodes | Kubelet rejects Pods that set `limits.pids` regardless of feature gate state. |

#Kubernetes #CloudNative #DevOps #Security #Linux

---

*Source: [Kubernetes v1.38: Per-Pod PID Limits in Alpha](https://kubernetes.io/blog/2026/12/23/kubernetes-v1-38-per-pod-pid-limits/)*
