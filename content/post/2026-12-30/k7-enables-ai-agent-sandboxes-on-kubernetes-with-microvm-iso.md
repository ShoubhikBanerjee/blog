---
title: "k7 Enables AI Agent Sandboxes on Kubernetes with MicroVM Isolation"
slug: "k7-enables-ai-agent-sandboxes-on-kubernetes-with-microvm-isolation"
description: "k7 runs AI agent sandboxes on your own Kubernetes cluster."
date: 2026-12-30T18:08:12+05:30
tags: [Kubernetes, AIAgents, Sandboxing, MicroVM]
categories: ["AI", "Cloud Computing", "Artificial Intelligence", "Containers", "Infrastructure"]
image: "https://avatars.githubusercontent.com/u/231723801?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# k7 Enables AI Agent Sandboxes on Kubernetes with MicroVM Isolation

k7 runs AI agent sandboxes on your own Kubernetes cluster.

## 🔍 Overview
- Each sandbox is a pod in its own microVM; k7 can pause, snapshot and fork it while it runs.
- k7 builds on the agent‑sandbox project and adds missing functionality as Kubernetes resources.
- The microVMs are provided by k7d, which runs on each node.
- A sandbox can run Docker without Docker‑in‑Docker and without a privileged pod.
- An egress policy can allow outbound traffic by CIDR or by domain name.
- k7 reports memory, CPU time and state per sandbox as Prometheus metrics and CloudEvents.
- k7 can suspend a sandbox on one node and resume it on another node that shares CPU vendor, family, profile and VMM version (tested between two AMD nodes). With an S3 bucket, a sandbox can also resume after its first node is gone.

## 🧩 How it works
- The daemon runs inside the sandbox’s microVM, next to your container, not inside it.
- It uses the VM’s own kernel and stores images on an ext4 disk with `overlay2`.
- Your container receives the `docker` command and a socket, needing no privileges or added capabilities.
- When a sandbox is forked, the copy includes the daemon, running containers, images and volumes.
- Each copy starts from the same memory and disk state; with `postFork: {hook: true}` each copy also receives fresh kernel randomness.
- Start services once, then fork them into many sandboxes; no copy pulls an image or starts a container again, and writes in one copy are not visible to others.
- A sandbox group consists of several sandboxes that work together (e.g., an agent and the services it calls). k7 forks the whole group from one consistent cut, so the copies still find each other.

## ⚙️ Key details
- **Docker support** – runs Docker without Docker‑in‑Docker and without a privileged pod.
- **Fork semantics** – includes daemon, containers, images, volumes; shares initial state, diverges after fork.
- **Policy enforcement** – a sandbox does not start until the selecting policy is in place; the built‑in k3s network plugin applies the policy shortly after.
- **Network policies** –
  | Policy type | Coverage |
  |-------------|----------|
  | CiliumNetworkPolicy | IP ranges and domain names |
  | Kubernetes NetworkPolicy | IP ranges only (domain rules need Cilium) |
- **Metrics** – memory, CPU time, state per sandbox as Prometheus metrics and CloudEvents for quotas and billing.
- **Migration** – suspend on one node, resume on another with matching CPU/VMM; supported across AMD nodes and with S3‑backed storage.

## 🚀 Availability
- Requires the same CPU vendor, family, CPU profile and VMM version on source and destination nodes.
- Tested between two AMD nodes; S3 bucket optional for resume after node loss.

## 💡 Why it matters
- Provides isolated AI agent execution without privileged pods.
- Enables rapid cloning of identical environments, reducing image pulls and container startups.
- Supplies per‑sandbox resource metrics for monitoring and billing.
- Supports flexible outbound network policies, with optional Cilium integration for domain‑level rules.


#Kubernetes #AIAgents #Sandboxing #MicroVM

---

*Source: [Katakate/k7](https://github.com/Katakate/k7)*
