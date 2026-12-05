---
title: "Snyk Labs releases agentic toolkit to build cryptography bills of materials"
slug: "snyk-labs-releases-agentic-toolkit-to-build-cryptography-bills-of-materials"
description: "Snyk Labs has released a toolkit that allows coding agents to build a cryptography bill of materials (CBOM) directly from a service's Docker image. This development follows the National Security..."
date: 2026-12-05T18:06:40+05:30
tags: [Snyk, NSA, PostQuantumCryptography, Cybersecurity, AIAgents, CBOM]
categories: ["AI", "Cybersecurity", "AI Agents", "Cryptography", "Software Development"]
image: "https://res.cloudinary.com/snyk/image/upload/v1686004185/feature-insights-context.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Snyk Labs releases agentic toolkit to build cryptography bills of materials

Snyk Labs has released a toolkit that allows coding agents to build a cryptography bill of materials (CBOM) directly from a service's Docker image. This development follows the National Security Agency's (NSA) December 2 advice for national security systems owners to immediately accelerate their move to post-quantum cryptography.

## 🔍 Overview

NSA advised that adversaries are already collecting encrypted information to decrypt once capabilities become available. In response to this and disclosures from frontier AI companies that weaken some cryptographic systems in use today, NSA recommends starting with an inventory of cryptographic dependencies. 

Snyk Labs built the CBOM Agentic Toolkit to address the fact that every TLS handshake, signed token, and certificate check depends on algorithms most teams have never listed. The toolkit focuses on the algorithms a service can actually reach, rather than everything that happens to sit on the filesystem.

## 🧩 How it works

The CBOM Agentic Toolkit is an experiment of a set of tools that allow an agent to build a CBOM straight from a service's Docker image. 

- **Invocation**: A single prompt to a coding agent, such as Claude Code, invokes a skill that lets the agent pull the image and inventory its packages, runtimes, and native crypto libraries.
- **Resolution and Probing**: The agent resolves the crypto stacks and probes what actually loads in a sandbox with no network access.
- **Tracing and Capture**: The process traces call sites and hand-rolled crypto, and captures a real TLS ClientHello.
- **Output**: The result is a validated CBOM per image.

A viewer shows the reachable crypto tree, from TLS 1.3 and 1.2 down to certificate verification, with the evidence and paths for every algorithm, and how each fares under a chosen compromise scenario. 

## ⚙️ Key details

Snyk Labs researchers began by scanning Snyk's own Docker images. They discovered that most images ship three to four separate SSL/TLS implementations, each with its own version and algorithm set. Most services touch cryptography only through TLS, but each library carries nearly every algorithm it supports. 

The evidence highlights a specific dependency chain:

- An agent image opens an mTLS connection to an LLM gateway.
- That connection runs through OpenSSL 3.0.2, loaded via CPython.
- The connection depends on three algorithms: X25519 for key exchange, AES-128-GCM for encryption, and ECDSA P-256 for signature verification.

The team did not write a line of cryptography code for the toolkit; instead, they noted that a Python service making an HTTPS call loads libssl via CPython's _ssl module, causing the agent's traffic to depend on key exchange and signature algorithms that no one chose on purpose.

## 💡 Why it matters

NSA's first step for migration is to inventory cryptographic dependencies, which includes both the cryptography you write and the cryptography you inherit. While Snyk's new rules flag public-key algorithms listed by NSA as migration targets across 21 languages in IDEs, CLIs, and pull request checks, the agentic toolkit addresses the deeper issue of inherited cryptography chosen by TLS libraries, language runtimes, and base images. This allows teams to identify dependencies that remain untracked when using AI models, which research suggests can bring in nearly three times as many untracked components.

![figure](https://res.cloudinary.com/snyk/image/upload/f_auto,c_limit,w_2560,q_auto/v1796408688/Screenshot_2026-12-04_at_1.24.22_PM_nmaqzc.png)

#Snyk #NSA #PostQuantumCryptography #Cybersecurity #AIAgents #CBOM

---

*Source: [NSA Post-Quantum Advisory: Start Your CBOM Today | Snyk](https://snyk.io/blog/nsa-post-quantum-cryptography-inventory-cbom/)*
