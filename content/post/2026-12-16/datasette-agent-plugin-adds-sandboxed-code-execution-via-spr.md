---
title: "Datasette Agent plugin adds sandboxed code execution via Sprites 2.0"
slug: "datasette-agent-plugin-adds-sandboxed-code-execution-via-sprites-2-0"
description: "Fly.io released Sprites 2.0, an upgraded version of their sandboxing product previously introduced in January. Concurrently, a new plugin for Datasette Agent was released, enabling agent sessions to..."
date: 2026-12-16T12:08:26+05:30
tags: [Flyio, Sprites, Datasette, CodeExecution, AIagents]
categories: ["AI", "Software Development", "AI Agents", "Data Engineering", "Cloud Computing"]
image: "https://img.youtube.com/vi/qYDOK5alwy8/maxresdefault.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Datasette Agent plugin adds sandboxed code execution via Sprites 2.0

Fly.io released Sprites 2.0, an upgraded version of their sandboxing product previously introduced in January. Concurrently, a new plugin for Datasette Agent was released, enabling agent sessions to execute code in a sandbox powered by this new Fly.io technology. This development supports the execution of data cleanup operations and arbitrary data imports that cannot be expressed using standard SQL queries.

## 🧩 How it works

- The `datasette-agent-sandbox-sprites` plugin acts as the first backend for a planned general `datasette-agent-sandbox` abstraction.
- It allows Datasette Agent sessions to run code in a sandbox environment provided by Fly.io's Sprites 2.0.
- This setup supports tasks like importing arbitrary data and performing data cleanup operations that go beyond SQL queries.

## 💡 Why it matters

- The plugin addresses the need for sandboxed code execution in Datasette Agent.
- It enables capabilities that are not expressible through SQL queries alone.
- The underlying abstraction is currently powered solely by the Sprites backend.

#Fly.io #Sprites #Datasette #CodeExecution #AIagents

---

*Source: [Using Fly Sprites as a sandboxed code execution environment for Datasette Agent (Advent Day 15)](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/)*
*Source: [Release: datasette-agent-sandbox-sprites 0.1a0](https://simonwillison.net/2026/Dec/15/datasette-agent-sandbox-sprites/)*
*Source: [Release: datasette-agent-sandbox 0.1a0](https://simonwillison.net/2026/Dec/15/datasette-agent-sandbox/)*
