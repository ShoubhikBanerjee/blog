---
title: "Kubernetes v1.38 graduates Workload-Aware Scheduling core to Beta"
slug: "kubernetes-v1-38-graduates-workload-aware-scheduling-core-to-beta"
description: "Kubernetes v1.38 marks the first time the entire core of the Workload-Aware Scheduling (WAS) feature is available in Beta. In this release, topology-aware scheduling and the CompositePodGroup API..."
date: 2026-12-18T12:07:47+05:30
tags: [Kubernetes, GangScheduling, K8s, ClusterScheduling, DevOps]
categories: ["AI", "Kubernetes", "Scheduling", "Cluster Management", "API Development"]
author: "Shoubhik Banerjee"
draft: false
---

# Kubernetes v1.38 graduates Workload-Aware Scheduling core to Beta

Kubernetes v1.38 marks the first time the entire core of the Workload-Aware Scheduling (WAS) feature is available in Beta. In this release, topology-aware scheduling and the CompositePodGroup API graduate to Beta, joining gang scheduling and workload-aware preemption, which reached Beta in v1.37. Although the plan was to graduate these features to General Availability (GA), work on preemption is still in progress, delaying GA to the target version v1.39.

## 🧩 How it works

The release focuses on making it obvious why a group is not being scheduled. During a PodGroup scheduling cycle, the kube-scheduler evaluates the Pods of a PodGroup one by one against a single snapshot of the cluster. PlacementFeasible plugins check whether the PodGroup meets its requirements after each Pod, allowing the scheduler to give up early if it cannot.

*   **GangScheduling**: Uses the placement feasibility check to enforce `minCount`. It no longer implements the `Permit` extension point, working instead through `PreEnqueue` and `PlacementFeasible`.
*   **CompositePodGroup**: For CompositePodGroups, the same check runs after each child group is evaluated, which is how GangScheduling enforces `minGroupCount`.
*   **Extension Point**: Starting with v1.38, you can configure `placementFeasible` in KubeSchedulerConfiguration. This allows out-of-tree plugins to add their own feasibility rules for PodGroups.

## 📉 Improved diagnostics

When a PodGroup fails as a whole, its Pods no longer repeat the group's failure details. Instead, the `PodScheduled` condition on the Pods points to the parent PodGroup. The details are reported once in the `PodGroupInitiallyScheduled` condition of the PodGroup itself.

*   **Failure details**: For a gang that cannot reach its `minCount`, the condition specifies how many Pods were scheduled, how many were found unschedulable, and how many were not evaluated yet.
*   **Error reasons**: A new `PodGroupError` reason separates configuration problems from capacity problems. If Pods do not use the same `schedulerName`, or if they do not match the group's priority or `preemptionPolicy`, the scheduler reports `PodGroupError` rather than attempting to schedule it.
*   **Naming consistency**: To prevent Pods from being placed according to an incorrect scheduling policy when a controller replaces a PodGroup, users should use a new name for every runtime PodGroup instance, derived from the UID of the owning object.

## ⚙️ Key details

*   **API Enforcement**: The `kube-apiserver` and `kube-scheduler` now enforce the same consistency rules at every level of a workload.
*   **Preemption**: Preemption prefers cheaper victims.
*   **Topology Performance**: Topology-aware scheduling remains fast in large clusters because it no longer evaluates every possible placement.
*   **Metrics Updates**: PodGroup scheduling and queue metrics now distinguish between standard and composite types using a new `entity` label (`podgroup` or `compositepodgroup`) in:
    *   `scheduler_podgroup_schedule_attempts_total`
    *   `scheduler_podgroup_scheduling_attempt_duration_seconds`
    *   `scheduler_podgroup_scheduling_algorithm_duration_seconds`

## 💡 Workload Controller Integration

Workload controllers receive a common language for these features. The building blocks embedded in their APIs graduate alongside the core, meaning gang scheduling or topology constraints look the same on a Job, Deployment, or any other workload that adopts them.

*   **Job Integration**: The integration built on these features is in Beta.
*   **Deployment Integration**: The integration debuts in Alpha.

## 🚀 Availability

All of these feature gates are disabled by default, as is the `scheduling.k8s.io/v1beta1` API group. The following components remain in Beta in v1.38:

*   Workload and PodGroup APIs
*   Gang scheduling
*   Workload-aware preemption

General Availability for these features is now targeted for v1.39.

#Kubernetes #GangScheduling #K8s #ClusterScheduling #DevOps

---

*Source: [Kubernetes v1.38: Workload-Aware Scheduling Core Is Now Beta](https://kubernetes.io/blog/2026/12/17/kubernetes-v1-38-workload-aware-scheduling/)*
