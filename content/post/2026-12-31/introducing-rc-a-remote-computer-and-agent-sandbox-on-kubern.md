---
title: "Introducing rc: A Remote Computer and Agent Sandbox on Kubernetes"
slug: "introducing-rc-a-remote-computer-and-agent-sandbox-on-kubernetes"
description: "A new development called `rc` has been introduced as a remote computer on Kubernetes, giving developers and coding agents persistent, scalable development environments while also serving as an agent..."
date: 2026-12-31T22:07:16+05:30
tags: [Kubernetes, DeveloperTools, AIAgents, CloudNative]
categories: ["AI", "Software Development", "Cloud Computing", "AI Agents"]
image: "https://avatars.githubusercontent.com/u/11081491?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Introducing rc: A Remote Computer and Agent Sandbox on Kubernetes

A new development called `rc` has been introduced as a remote computer on Kubernetes, giving developers and coding agents persistent, scalable development environments while also serving as an agent sandbox and reinforcement learning environment on existing Kubernetes clusters.

## 🔍 Overview
- `rc` is under active development.
- Its Custom Resource Definitions are currently `v1alpha1` and may change between releases.
- It composes a handful of Kubernetes custom resources into a repeatable software factory.

## 🧩 How it works
- Repositories are mirrored once into cluster storage (`Repository`), allowing independent `Worktree` volumes to be branched via CSI copy-on-write cloning where only modified blocks consume extra space and branching takes seconds.
- Compilers, runtimes (`pixi`, `proto`, `mise`), and shared caches are built once in a `WorkspaceEnvironment` and mounted across every Workspace to cut startup time dramatically.
- `rc-kube` supervises builds, dev servers, and agents inside persistent Pods to allow closing lids, switching devices, or fanning out parallel agents, and automatically archives idle homes to S3 or NAS object storage.

## ⚙️ Key details

| Binary | Description |
| :--- | :--- |
| `rc-manager` | Reconciles all `rc` CRDs and serves the optional Data Plane Gateway. |
| `rc-kube` | In-Pod process supervisor, resident service manager, `enva` environment switcher, and opt-in `execd` / `envd` / SSH server injected automatically on Linux via `ImageVolume`. |
| `rcctl` | Day-to-day CLI over your existing kubeconfig for repositories, worktrees, environments, workspaces, credentials, devices, file copy, and diagnostics. |

## 🚀 Availability
- `rc` ships three binaries: `rc-manager`, `rc-kube`, and `rcctl`.
- `rcctl` can be installed via Homebrew, GitHub Releases, or `go install`.

#Kubernetes #DeveloperTools #AIAgents #CloudNative

---

*Source: [nekomeowww/rc](https://github.com/nekomeowww/rc)*
