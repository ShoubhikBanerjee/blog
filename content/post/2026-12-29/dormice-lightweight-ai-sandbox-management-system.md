---
title: "Dormice: Lightweight AI Sandbox Management System"
slug: "dormice-lightweight-ai-sandbox-management-system"
description: "Dormice is a lightweight, self-contained system for managing AI sandboxes, offering a full lifecycle from creation to archiving. It operates on a single daemon, SQLite ledger, and port, without..."
date: 2026-12-29T12:07:14+05:30
tags: [Dormice, AI, Sandbox, Management, E2B, Lightweight]
categories: ["AI", "AI Tools", "Software Development", "Cloud Computing", "DevOps"]
image: "https://avatars.githubusercontent.com/u/287932844?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Dormice: Lightweight AI Sandbox Management System

Dormice is a lightweight, self-contained system for managing AI sandboxes, offering a full lifecycle from creation to archiving. It operates on a single daemon, SQLite ledger, and port, without Kubernetes or external databases.

## 🔍 Overview
- Full sandbox lifecycle: create → freeze → stop → archive → restore
- Freezing reduces memory usage from 1 GiB to ~5 MiB
- Waking a sandbox takes ~50 ms
- Compatible with E2B SDK and CLI

## 🧩 How it works
- One daemon, one SQLite ledger, one port
- No Kubernetes or external database
- Idempotent installer for upgrades and repairs
- `dor doctor` command for installation verification
- Second machine joins fleet with one command
- Plain HTTP RPC for API communication

## ⚙️ Key details
- Official `e2b` SDK works with two URL changes
- One command installation on bare Ubuntu/Debian x86_64
- Documentation in AI-readable format
- Daemon speaks E2B protocol on two prefixes
- Sandbox lifecycle policies: pause, connect, disconnect
- Live streaming, background execution, stdin sending, killing, listing, environment variables

## 🚀 Availability
- Native TypeScript client: `@dormice/sdk`
- Documentation site emits AI-readable files
- Manual in Agent Skills format for coding agents
- `dor` CLI for operator side

## 💡 Why it matters
- Lightweight and self-contained
- Full sandbox lifecycle management
- Compatible with existing E2B tools
- AI-readable documentation and manual
- Easy installation and upgrades

#Dormice #AI #Sandbox #Management #E2B #Lightweight

---

*Source: [BitMiracle-AI/Dormice](https://github.com/BitMiracle-AI/Dormice)*
