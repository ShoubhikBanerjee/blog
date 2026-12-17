---
title: "Snyk Deploys Post-Quantum Security and Accelerates AI Agent Adoption"
slug: "snyk-deploys-post-quantum-security-and-accelerates-ai-agent-adoption"
description: "In early December, Snyk responded to a National Security Agency (NSA) advisory by rapidly deploying post-quantum cryptography detection and advancing its internal use of AI agents for software..."
date: 2026-12-17T06:12:31+05:30
tags: [Snyk, PostQuantum, AIagents, Security, DevSecOps]
categories: ["AI", "Security", "AI Agents", "Software Development", "Quantum Computing"]
image: "https://res.cloudinary.com/snyk/image/upload/v1671633727/wordpress-sync/Feature-5FoCS1.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Snyk Deploys Post-Quantum Security and Accelerates AI Agent Adoption

In early December, Snyk responded to a National Security Agency (NSA) advisory by rapidly deploying post-quantum cryptography detection and advancing its internal use of AI agents for software development.

## 🛡️ Post-Quantum Security Response

The NSA advised an immediate transition to post-quantum cryptography, warning that adversaries are already collecting encrypted information to decrypt once quantum capabilities become available. Snyk's response included:

- **Rapid Detection Rule**: Within hours of the advisory, a Snyk Code rule to detect quantum-vulnerable cryptography was merged.
- **Wide Availability**: By the next morning, the rule was live in 21 languages across IDE, CLI, pull requests, and source control integrations.
- **Development Process**: The rule was built and tested using Forge, an agent-powered system Snyk uses to build software.
- **Additional Shipments**: The same week, Snyk API & Web shipped a finding for TLS servers that do not negotiate post-quantum key exchange.
- **Open Source Toolkit**: Another team prototyped an agentic toolkit for building a cryptographic bill of materials the same day the advisory landed, and Snyk Labs open-sourced it.

## 🤖 AI Agent Development and Security

Snyk's work on securing AI agents began in 2025 with a small research team, including researchers who joined from Invariant Labs, an ETH Zurich spinout. This work evolved into Evo by Snyk, established on the principle that "the generator cannot be the validator." Code written by an agent requires a check from a different source. Key findings from this research include:

- **Toxic Flows**: An agent connected to MCP servers can be steered by what it reads into leaking data.
- **Toxic Skills**: Among 3,984 agent skills scanned, 36.82% carried a security flaw, and 76 contained malicious payloads.

## 📈 Productivity and Adoption Metrics

Snyk prioritized standardizing how code is built and tested by agents. In August, fewer than half of active repositories had an AGENTS.md file; by September, more than 95% across R&D did. This shift resulted in significant operational changes:

- **Code Migration**: One team moved its product onto a new data model in an eight-week sprint, with nearly all code written by agents.
- **Code Cleanup**: A team deleted 80,000 lines of dead code (about 12% of its codebase) and 64 stale feature flags.
- **Review Speed**: Agent reviews covered 1,600 pull requests across 150 repositories in four days.
- **Optimization Discovery**: One review agent suggested an optimization that cut a production index migration on a 2-million-row table from more than 30 minutes to 105 seconds.
- **Cross-Platform Testing**: Agents built and passed tests for a 1.2-million-line engine on Mac in seven hours, on a codebase that had only ever run on Linux.
- **Stalled Migration**: Another team finished a migration that had stalled for a year, covering 3,000 files across seven repositories.

## 📊 Key Statistics

| Metric | Change/Value |
| :--- | :--- |
| Merged PRs per person/day | Rose from 0.44 (May) to 0.94 (September) |
| AI work run by agents | Grew from 1.9% (June) to 37.8% (September) |
| AI-signed commits | 56% of merged PRs by October |
| Median merged PRs per engineer/week | Rose 148% between Q4 2025 and Q3 2026 |

#Snyk #PostQuantum #AIagents #Security #DevSecOps

---

*Source: [What Building Our Software Factory Taught Us | Snyk](https://snyk.io/blog/building-snyk-software-factory-ai-agents/)*
