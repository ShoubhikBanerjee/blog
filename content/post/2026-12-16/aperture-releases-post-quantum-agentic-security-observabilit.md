---
title: "Aperture releases post-quantum agentic security observability platform"
slug: "aperture-releases-post-quantum-agentic-security-observability-platform"
description: "Aperture has introduced a new agentic security observability platform consisting of a lightweight cross-platform sensor and a central server designed to answer security questions regarding AI agents..."
date: 2026-12-16T22:11:09+05:30
tags: [AgenticSecurity, PostQuantumCryptography, AIobservability, DevSecOps, Cybersecurity]
categories: ["AI", "Cybersecurity", "AI Agents", "Post-Quantum Computing", "Software Development"]
image: "https://avatars.githubusercontent.com/u/8452945?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Aperture releases post-quantum agentic security observability platform

Aperture has introduced a new agentic security observability platform consisting of a lightweight cross-platform sensor and a central server designed to answer security questions regarding AI agents on corporate fleets. The system is currently at version v0.11.x, described as feature-complete with detection, enforcement, governance, coverage, interop, and dashboard surfaces shipped.

## 🔍 Overview
The platform is built around two main components: a lightweight sensor and a central server.
- **Sensor:** A static binary of approximately 10 MB supporting macOS, Linux, and Windows.
- **Server:** A central component handling sealed ingest, persistence, and governance.

## ⚙️ Key Details
**Post-Quantum Cryptography
Aperture utilizes a post-quantum-only, end-to-end encryption strategy:
- ML-KEM-1024 sealing.
- ML-DSA-65/87 signatures.
- AES-256-GCM.
- No RSA, ECDH, or X25519 are present in controlled code paths; a CI audit fails the build if classical asymmetric primitives are detected.
- Releases carry an ML-DSA-87 root signature for offline verification.

**Policy and Data Handling
- **Policy Engine:** First records decisions and publishes projection reports. Enforcement (allow, hold, block, redact) is opt-in, class-by-class, and fail-closed.
- **Data Privacy:** Raw secrets never leave the device due to on-device redaction. Prompt text is not stored in the database. Transcripts are opt-in and sealed in ciphertext-only format. Findings are leads for human review, not automated conclusions.
- **Auditability:** Holds, approvals, access reviews, revocations, and retrievals are audit-logged. Deterministic IDs ensure re-pushes merge rather than double-count, and findings recur on a single row to prevent flooding.

## 🧩 How It Works
The system is composed of several distinct modules, each implemented in specific languages:

| Component | Language | Key Features |
| :--- | :--- | :--- |
| `sensor/` | Go | 21 source surfaces (including Claude Code, Codex, Cursor, Gemini CLI, Copilot, VS Code, and others). Features include MCP/credential discovery, prompt-secret detection, on-device redaction, lossless sealed push, and self-healing collectors. |
| `server/` | TypeScript | Sealed ingest with dedup, Postgres persistence, identity graph, findings engine, observe-mode policy, governance, tamper-evident audit chain, RBAC, OIDC, and OTLP ingest. |
| `web/` | React | Token-gated SPA at `/app` with overview, session browsers, findings, and governance dashboards. |
| `client/` | TypeScript | Zero-dependency SDK with OpenAPI 3.1 support and read-only MCP tools. |
| `contract/` | Shared | Event fixtures and cross-language PQC vectors tested by both pipelines. |

The `sensor/` component supports 21 source surfaces, including Claude Code, Codex, Cursor IDE + CLI, OpenCode, Gemini CLI, Copilot CLI, VS Code/Copilot Chat, Roo/Cline family, Goose, Aider, Warp, Zed, Continue, Amp, LM Studio, Qwen Code, Kiro, OpenHands, and Claude Desktop/Cowork. It also captures browser/OS-assistant usage metadata and performs vault migration, preferring Bitwarden MCP.

## 🚀 Availability
- Releases are cut automatically every 5 commits to main, including signed checksums and six prebuilt sensor binaries.
- Deployment requires Docker with Compose v2.
- The system can be initialized by generating an ML-KEM-1024 ingest keypair into `.env`.
- For real deployments, `APERTURE_DEMO=0` must be set with unique secrets, and `APERTURE_TLS_TERMINATED=1` should be configured behind a trusted TLS proxy. The server refuses demo credentials and plaintext non-loopback startup outside of demo mode.

#AgenticSecurity #PostQuantumCryptography #AIobservability #DevSecOps #Cybersecurity

---

*Source: [therandomsecurityguy/aperture](https://github.com/therandomsecurityguy/aperture)*
