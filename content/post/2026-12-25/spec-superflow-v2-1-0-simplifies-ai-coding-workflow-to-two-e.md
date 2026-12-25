---
title: "spec-superflow v2.1.0 Simplifies AI Coding Workflow to Two Entry Points"
slug: "spec-superflow-v2-1-0-simplifies-ai-coding-workflow-to-two-entry-points"
description: "spec-superflow, an AI programming workflow plugin that fuses the OpenSpec structured planning engine with Superpowers execution discipline at the source-code level, has shipped v2.1.0. The update..."
date: 2026-12-25T22:06:45+05:30
tags: [specsuperflow, OpenSpec, Superpowers, AIworkflow, devtools]
categories: ["AI", "AI Coding Tools", "Developer Productivity", "Software Engineering", "AI Agents"]
image: "https://avatars.githubusercontent.com/u/11827533?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# spec-superflow v2.1.0 Simplifies AI Coding Workflow to Two Entry Points

spec-superflow, an AI programming workflow plugin that fuses the OpenSpec structured planning engine with Superpowers execution discipline at the source-code level, has shipped v2.1.0. The update converges all new-task entry points down to two paths and trims the default execution chain to a single final review and a single final verification pass.

## 🔍 Overview

- Combines OpenSpec's structured planning with Superpowers' verification discipline into a self-contained plugin.
- Supports 17 platforms and ships 9 skills.
- Spec-first and contract-driven by design.
- Current version: `v2.1.0`.
- Requires Node.js 20+.

## 🧩 How It Works

v2 collapses new tasks into two entry points:

| Entry point | When to use |
|---|---|
| Direct execution | Clear, small changes that don't need scope negotiation. |
| Short plan first | Changes whose scope must be jointly confirmed before execution. |

Default behavior is deliberately low-cost:

- Work is executed serially within the current session.
- One final review covers the complete Git range.
- One final verification runs via `workflow complete`.
- Ordinary debugging stays in the execution phase; failures are fixed and retried there, never written as passes.
- Sub-agents, wave-by-wave review, and worktree creation are all opt-in; the default chain creates none of them.
- The `planned` path additionally checks task, final-review, and existing delta-spec sync status.

Skill modules are loaded on demand rather than walked through as a fixed nine-stage pipeline each time.

## ⚙️ Key Details

- v2 removes the new-task mode questionnaire and the hand-written `execution-contract.md`; a single execution plan is the only execution basis.
- The plugin does not generate planning packages, recommended receipts, or execution contracts; it records only the user-requested scope and the final verification result.
- Existing in-flight changes recover by their original state, approval records, and review results. They are not auto-migrated or reset.
- Failed reviews must reference a stable issue ID. The same issue three consecutive times triggers manual arbitration; unrelated issues do not accumulate into a dead loop.
- A result of `accepted-risk` is recorded only when the user explicitly agrees to ship with known issues. The original failure record is preserved, and no auto-merge occurs.
- Missing or corrupted authorization records, review results, or Git range information produce explicit errors; the tool does not substitute defaults to fake a pass.
- Verification failure, an empty Git review range, or corrupted records all block completion.
- By default, a feature branch is created in the current checkout to reduce directory switching and path drift. Isolation metadata records the target repo, branch, and path; recovery must match that record. `ssf finish` operates only on verified isolation branches; on verification failure the branch and working directory are preserved for fixing.
- Skill and the same-version CLI runtime are upgraded together by Marketplace and per-platform installers. Skill calls only the runtime inside the current install package, so a stale `ssf` on `PATH` is not picked up.
- For Codex, SessionStart auto-injection is not enabled; users call `workflow-start` on demand or resume after entering an existing spec-superflow change.

## 🚀 Availability

- Distributed through the Marketplace and individual platform installers across all 17 supported platforms.
- Upgrades bundle the Skill with its matching CLI runtime version.
- Node.js 20+ is the minimum runtime requirement.

#spec-superflow #OpenSpec #Superpowers #AI-workflow #devtools

---

*Source: [MageByte-Zero/spec-superflow](https://github.com/MageByte-Zero/spec-superflow)*
