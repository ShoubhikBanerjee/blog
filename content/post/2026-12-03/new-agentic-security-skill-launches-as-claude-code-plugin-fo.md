---
title: "New Agentic Security Skill Launches as Claude Code Plugin for Solana Programs"
slug: "new-agentic-security-skill-launches-as-claude-code-plugin-for-solana-programs"
description: "A new AI development has introduced `auditor-skill`, a security plugin for Claude Code and a collection of skill files that any LLM agent can follow. This agentic security tool provides a full..."
date: 2026-12-03T22:10:54+05:30
tags: [Solana, AIagents, ClaudeCode, Cybersecurity, Blockchain]
categories: ["AI", "AI Agents", "Blockchain Technology", "Software Security"]
image: "https://avatars.githubusercontent.com/u/231034025?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New Agentic Security Skill Launches as Claude Code Plugin for Solana Programs

A new AI development has introduced `auditor-skill`, a security plugin for Claude Code and a collection of skill files that any LLM agent can follow. This agentic security tool provides a full audit-firm lifecycle for Solana programs and associated software stacks, generating executable proofs-of-concept (PoCs) alongside fix patches.

## 🔍 Overview

Unlike traditional SaaS products, `auditor-skill` is installed directly for your agent, outside of the repository being audited, or sent to an LLM API. It provides deep coverage of on-chain programs—supporting Anchor, native, and Pinocchio frameworks—as well as the rest of the software stack, including TypeScript and Rust services, web frontends, Python, Go, Java, Ruby, PHP, CI workflows, infrastructure, and AI agent components. By default, the plugin runs flows automatically using resume rules in any repository you open.

## ⚙️ Key Features

* **Comprehensive Checklists**: Analyzes code using 1,479 verification items across 20 checklists (or security domains) and tests against 144 real-world attack vectors.
* **Rigor Gates**: To prevent AI over-reporting, any finding with a severity of 6 or higher must survive a validation gate or be downgraded. Every analyzed item receives an explicit pass or fail verdict.
* **Four Run Depths**: Offers Quick mode for a change, Standard for a module, Full for a release, and CI mode for every pull request.
* **Deep Solana Coverage**: Covers 13 protocol methodologies, including AMM/CLMM, lending, perps, oracles, stablecoins, liquid staking, governance, bridges, multisig/custody, Token-2022, NFT marketplaces, launchpads, and token registries.

## 🛠️ Supported Commands

The tool operates through a variety of specific terminal commands:

| Command | Action |
| :--- | :--- |
| `/auditor:diff-audit` | Checks branch changes against `main` and writes results to `PR-REPORT.md`. |
| `/auditor:audit-cycle` | Runs a complete, unattended audit-firm lifecycle from intake to synthesis. |
| `/auditor:audit-assist` | Executes the audit lifecycle but pauses at checkpoints for user confirmation. |
| `/auditor:threat-model --bootstrap` | Builds a threat model starting from removed account guards, reverts, prior audits, and incidents. |
| `/auditor:poc` | Builds a runnable exploit to assert the validity of a discovered flaw. |
| `/auditor:patch` | Drafts a minimal fix and proves it successfully reverts the generated exploit. |

## 🚀 Installation

To install the plugin within Claude Code, use these commands:

```
/plugin marketplace add solanabr/auditor-skill
/plugin install auditor
```

## ⚠️ Limitations and Security

This tool is designed as a first pass and does not replace a professional audit. An AI auditor cannot perform social engineering assessments, legal compliance evaluations, or domain-specific business-logic reviews. Before launching on mainnet, projects should pair this tool with a human audit.

To ensure local safety when building and testing projects, the tool includes a strict mode that prevents untrusted build scripts, proc-macros, and language server plugins from executing unauthorized tasks. Additionally, the tool's incident commands only generate proposals; they do not have the authority to sign transactions, send funds, or execute freeze or pause operations.

#Solana #AIagents #ClaudeCode #Cybersecurity #Blockchain

---

*Source: [solanabr/auditor-skill](https://github.com/solanabr/auditor-skill)*
