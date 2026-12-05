---
title: "Clawker releases open-source sandbox for isolated AI coding agents"
slug: "clawker-releases-open-source-sandbox-for-isolated-ai-coding-agents"
description: "Clawker is a free, open-source, self-hosted AI coding agent sandbox that runs agent harnesses like Claude Code and Codex in isolated Docker containers on macOS or Linux hosts."
date: 2026-12-05T06:14:28+05:30
tags: [Clawker, AIAgents, DevSecOps, Docker, OpenSource]
categories: ["AI", "AI Agents", "Developer Tools", "Security", "DevOps"]
image: "https://avatars.githubusercontent.com/u/8697299?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Clawker releases open-source sandbox for isolated AI coding agents

Clawker is a free, open-source, self-hosted AI coding agent sandbox that runs agent harnesses like Claude Code and Codex in isolated Docker containers on macOS or Linux hosts.

## 🔍 Overview
Clawker provides a CLI for running coding agents in an isolated environment. It ships with embedded harness bundles for Claude Code and OpenAI Codex, and allows users to add other coding-agent CLIs by authoring a bundle. The tool uses the moby SDK rather than passing commands directly to the Docker CLI.

## 🧩 How it works
The system operates on a per-host control plane and per-container supervision model:
*   **Control Plane:** A `clawker-controlplane` container runs as a long-lived supervisor, managing firewall lifecycle, eBPF program lifetime, agent identity registry, and the command channel to every agent's `clawkerd`.
*   **Per-Container Supervision:** Each container runs a `clawkerd` daemon as PID 1, which handles signal forwarding, drops privileges to the unprivileged `clawker` user, and supervises the harness for the container's lifetime.
*   **Image Building:** No Dockerfile is required. Images build on a pinned Debian substrate with common tools (git, curl, vim, zsh, ripgrep) preinstalled. A shared per-project base image carries build packages, language stacks (go, node, python, rust, java, ruby, cpp, dotnet), and custom instructions, with a thin per-harness image layered on top.

## ⚙️ Key details
Security and isolation are enforced through a dedicated Docker network and an L4-L7 firewall stack:
*   **Network Isolation:** All containers run in the `clawker-net` network. Inside this network, an agent can only reach the firewall and the control plane, never another agent. The container never connects to the host proxy directly; `clawkerd` sends requests to the control plane, which authorizes them and relays them via an mTLS stream to the host proxy.
*   **Firewall Rules:** eBPF cgroup programs allow only TCP stream and UDP datagram sockets. Raw, ICMP, SCTP, UDP-Lite, MPTCP, and SEQPACKET sockets are denied at creation. Unlisted domains never resolve via a custom CoreDNS (NXDOMAIN). Allowed traffic goes through Envoy, which terminates TLS with per-domain MITM certificates for HTTPS, WebSocket, and HTTP/3 rules. Native IPv6 is denied, while IPv4 and IPv4-mapped IPv6 are routed.
*   **Credential Handling:** Credentials are not copied into the container. Users authenticate once inside the container using browser flows proxied to the host, with logins persisting in the harness's config volume. SSH and GPG agent forwarding from the host is supported via muxrpc for zero-config access to private repositories and commit signing.

## 🚀 Availability
Clawker is available as a free, open-source tool. It supports bind or snapshot workspace modes, allowing users to mount repositories for live editing or copy them for pure isolation. It also offers fresh or copy agent modes to stage host settings, plugins, and skills into the container.

| Feature | Description |
| :--- | :--- |
| **Workspace Modes** | Bind or snapshot repository mounting |
| **Agent Modes** | Fresh start or staging host settings/plugins |
| **Environment Variables** | Set or copy env vars and files from host at runtime |
| **Post-Init Scripts** | Injectable bash script for MCP setup before harness launch |
| **Command Aliases** | One-word shortcuts expanded to full clawker invocations |
| **Git Worktrees** | Automatic management via worktree flags in run/create commands |

#Clawker #AIAgents #DevSecOps #Docker #OpenSource

---

*Source: [schmitthub/clawker](https://github.com/schmitthub/clawker)*
*Source: [amurgola/LumaBrowser](https://github.com/amurgola/LumaBrowser)*
