---
title: "kars: Azure’s Open‑Source, Hardened Kubernetes Runtime for AI Agents"
slug: "kars-azures-opensource-hardened-kubernetes-runtime-for-ai-agents"
description: "Intro paragraph: Microsoft Azure’s Cloud Native team released kars, an open‑source Agent Reference Stack for Kubernetes that runs AI agents inside hardened sandboxes and uses a Rust‑based inference..."
date: 2026-12-10T22:09:02+05:30
tags: [Azure, Kubernetes, AIAgents, OpenSource, SecureRuntime]
categories: ["AI", "Cloud Native", "AI Agents", "Kubernetes", "Security"]
image: "https://avatars.githubusercontent.com/u/6844498?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# kars: Azure’s Open‑Source, Hardened Kubernetes Runtime for AI Agents

Intro paragraph: Microsoft Azure’s Cloud Native team released kars, an open‑source Agent Reference Stack for Kubernetes that runs AI agents inside hardened sandboxes and uses a Rust‑based inference router.

## 🔍 Overview
- kars is an Agent Reference Stack for Kubernetes.
- It is a fully open‑source reference implementation from the Azure Cloud Native team.
- Provides a secure, Kubernetes‑native runtime for AI agents.

## 🧩 How it Works
- Each AI agent runs in a hardened sandbox.
- The sandbox has zero credentials and no network of its own.
- The agent runs under a different UID than the router (UID 1000) and never sees an Azure key.
- A Rust inference router brokers every external call and holds the credential.
- The router enforces identity, content safety, governance, and audit.
- Inter‑agent messaging is end‑to‑end encrypted using the Signal Protocol; the relay sees only ciphertext.
- The router includes an egress guard and an iptables safety net that limits the agent UID to the router locally.
- One CLI command connects from a laptop to AKS.
- Installation and usage commands: `npm i -g @kars-runtime/cli`, `kars dev --release --target local-k8s`, `kars connect dev-agent`.
- First run: pick a provider, and kars brings up the controller, the encrypted mesh, and a sandboxed agent on a local kind cluster.
- `kars dev --target local-k8s` runs the agent in kind using the same Helm chart, NetworkPolicies, and sidecars as production AKS.

## ⚙️ Key Details
| Component | Feature |
|-----------|---------|
| Agent container | UID 1000, no network |
| Inference Router | Rust |
| Identity | Entra Agent ID |
| Content Safety | Foundry inline |
| Token budget | Rate limit |
| Tool policy | Governance (AGT) |
| Audit | Tamper‑evident chain |

## 🚀 Availability
- kars is available as an open‑source project.
- Install via `npm i -g @kars-runtime/cli`.
- Run locally with `kars dev --target local-k8s`.
- Connect agents with `kars connect dev-agent`.

## 💡 Why it Matters
- In production, a single prompt‑injected agent could reach an Azure subscription, a GitHub org, or customer data; kars mitigates this blast radius.
- Zero‑trust agent process with a router holding credentials reduces risk.
- Fleet operations are GitOps‑native and observable through the Headlamp plugin, a Kubernetes dashboard for agent sandboxes, policy CRDs, and trust topology.
- Long‑term, kars aligns architecturally with upstream community efforts such as kubernetes‑sigs/agent‑sandbox (isolated pod primitives) and agentgateway (edge/protocol routing).
- Designed with composability, kars can grow toward a broader cloud‑native agentic stack as standards mature.

#Azure #Kubernetes #AIAgents #OpenSource #SecureRuntime

---

*Source: [Azure/kars](https://github.com/Azure/kars)*
