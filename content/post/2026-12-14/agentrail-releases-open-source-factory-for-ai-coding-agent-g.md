---
title: "AgentRail releases open-source factory for AI coding agent governance"
slug: "agentrail-releases-open-source-factory-for-ai-coding-agent-governance"
description: "AgentRail has released an open-source, local-first software factory designed to manage AI coding agents. The system enables teams to run agents in sandboxed environments with strict security..."
date: 2026-12-14T22:09:14+05:30
tags: [AIagents, OpenSource, DevOps, SoftwareEngineering]
categories: ["AI", "AI Agents", "Developer Tools", "Open Source", "Infrastructure"]
image: "https://avatars.githubusercontent.com/u/224778176?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# AgentRail releases open-source factory for AI coding agent governance

AgentRail has released an open-source, local-first software factory designed to manage AI coding agents. The system enables teams to run agents in sandboxed environments with strict security controls, offline verification gates, and human approval workflows before code is merged.

## 🧩 How it works
The core operational loop involves agents proposing changes, which are then verified by offline deterministic gates. Humans approve the exact plan or commit SHA before isolated effectors apply the changes, with outcomes and costs recorded in a ledger.

*   **Zero-Credential Sandboxes:** Agent sandboxes hold no GitHub tokens, `~/.ssh` keys, or upstream model API keys.
*   **Offline Verification:** Proposed commits are re-checked out in fresh, offline verifier containers (using `--network=none`) before human approval.
*   **Multi-Agent Support:** The system runs Claude Code, OpenAI Codex, Gemini CLI, OpenCode, Pi, or ACP agents on repositories.

## ⚙️ Key details
The platform provides team governance, versioned policies, and configurable workflows to manage agent behavior and approvals across distributed teams.

| Component | Function |
| :--- | :--- |
| **Team Governance** | Shared approval inbox, versioned Team Policies, CODEOWNERS rules, and separation-of-duties logic (`exclude: [agent, last_pusher]`). |
| **Approval Channels** | Approvals occur via Web UI, GitHub Reviews, and Slack cards, including native mobile approvals in `apps/hosted`. |
| **Context Management** | Team-mode context records are stored on a coordinator, replicated read-only to peers, and packed into agent prompts. |
| **Factory as Code** | Workflows, gates, and CEL risk rules live in `.factory/` directories, supported by offline JSON Schema completion and a browser-based Config Studio. |
| **Spend Control** | Per-run token and dollar caps, along with daily admission budgets, keep model spend bounded. |

## 🏗️ Deployment & Availability
The project is built by AgentRail and includes a `factory` CLI, web app, and self-hosted server. It supports a progressive deployment model starting locally and scaling to team or self-hosted environments:

*   **Local:** Runs on a laptop with SQLite.
*   **Team:** Peer workers and read-only replicas connect over Tailscale or Headscale.
*   **Self-Hosted:** Uses `apps/hosted` with Postgres Row-Level Security (RLS).

## 🚀 Validated Workflows
Examples under `examples/workflows/` are validated in CI across code and operations domains. Supported workflow patterns include:

*   **Verify-only PR gates:** Run offline gates on PRs opened by agents or people via GitHub Actions.
*   **Issue to merged PR:** Triage, risk-gated review, sandboxed implementation, offline gates, exact-SHA approval, and post-merge watch.
*   **Parallel split-feature fan-out:** Partition features across parallel agent runs and verify combined diffs.
*   **Performance optimization loop:** Run parallel agent generations against deterministic benchmarks using Pareto selection.
*   **SRE incident investigation:** Read-only investigation from alerts producing cited hypotheses.
*   **DevOps / IaC plan & apply:** Generate infrastructure plans, enforce OPA/Checkov policy gates, and apply via isolated effectors.

#AIagents #OpenSource #DevOps #SoftwareEngineering

---

*Source: [agentrail-co/software-factory](https://github.com/agentrail-co/software-factory)*
