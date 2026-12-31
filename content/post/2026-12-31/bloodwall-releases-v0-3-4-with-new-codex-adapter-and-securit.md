---
title: "Bloodwall releases v0.3.4 with new Codex adapter and security hardening"
slug: "bloodwall-releases-v0-3-4-with-new-codex-adapter-and-security-hardening"
description: "Bloodwall is an agent security firewall for Claude Code hooks, released at version 0.3.4 on 2026-12-29. Written in the Blood programming language, it functions as a local, single-binary hook that..."
date: 2026-12-31T22:07:16+05:30
tags: [Bloodwall, ClaudeCode, CodingAgents, Security, DevTools]
categories: ["AI", "AI Agents", "Security", "Developer Tools", "Open Source"]
image: "https://avatars.githubusercontent.com/u/259196357?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Bloodwall releases v0.3.4 with new Codex adapter and security hardening

Bloodwall is an agent security firewall for Claude Code hooks, released at version 0.3.4 on 2026-12-29. Written in the Blood programming language, it functions as a local, single-binary hook that sits between coding agents and the model, combining secret redaction, credential guarding, MCP security scanning, and token cost management without making network calls or collecting telemetry.

## 🧩 How it works
Bloodwall operates locally to intercept and secure data flows. Secrets in tool output are redacted before the model reads them, and credential files are denied before a tool attempts to open them. The system includes a brake for runaway loops and session token spend, and MCP servers and skills are scanned and hash-pinned before installation. 

Because the hook contract requires the response shape to match the agent runtime's sent shape byte-for-byte, every supported shape is backed by recorded real payloads. Unknown plain shapes are redacted in a shape-preserving manner, while image payloads that cannot be safely rewritten are passed through. Oversized payloads are withheld rather than passed.

## ⚙️ Key details
- **Platform Support**: The hook contract is proven on Claude Code. OpenCode and Codex adapters run the same engine, verified against their real runtimes with local mock providers. A Cursor adapter prototype is mock-verified only.
- **New in v0.3.4**: Codex adapter, reversible dedup (opt-in, off by default), and shell/scan hardening, built on top of v0.3.3.
- **Testing**: Covered by 162 package tests. CI confirms green build, test, and smoke-run results for Linux x86_64, Linux arm64, macOS arm64, and Windows x86_64.
- **Unreleased Features**: Several features remain on the main branch but are not included in v0.3.4, including an outbound secret guard, loop-cycle detection, `explain`/`verify` commands, Blood-manifest scan, seven session guards, skill-bundle pinning, persistence-write guard, `scan --as-consumer`, and a new-dependency install guard.
- **Requirements**: Building from source requires Blood 0.0.28 and Clang 16+.

## 🚀 Availability
Release binaries are provided as CI artifacts. An `install.sh` script is available in the repository, which can be run with a pinned version (e.g., `sh install.sh v0.3.4`). The script downloads the release binary for the user's platform, verifies it against the release SHA256SUMS.txt, and places it in `~/.local/bin/bloodwall`. 

Installation is non-invasive; re-running the installer to upgrade replaces the binary in place without modifying hooks or config. Users can add the `--init` flag to merge hooks into Claude Code settings and run `doctor` to check wiring and prune expired state. A `demo.sh` script is provided to run the whole flow on synthetic fixtures in a few seconds.

## 💡 Why it matters
Bloodwall addresses the security risks inherent in coding agents that have access to local file systems and external tools. By operating entirely locally with no telemetry or network calls, it provides a secure boundary for sensitive data and credentials without relying on external services. The use of recorded real payloads ensures compatibility with various agent runtimes, making it a robust tool for developers integrating AI assistants into their workflows.

#Bloodwall #ClaudeCode #CodingAgents #Security #DevTools

---

*Source: [yanstd888/bloodwall](https://github.com/yanstd888/bloodwall)*
