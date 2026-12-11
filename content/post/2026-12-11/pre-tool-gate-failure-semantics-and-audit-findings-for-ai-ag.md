---
title: "Pre-Tool Gate Failure Semantics and Audit Findings for AI Agent Harnesses"
slug: "pre-tool-gate-failure-semantics-and-audit-findings-for-ai-agent-harnesses"
description: "Recent technical work models the behavior of pre-tool gates in production AI agent harnesses, moving beyond binary security classifications to account for software failure modes like crashes,..."
date: 2026-12-11T22:18:39+05:30
tags: [AIAgents, Security, LLMEvaluation, SoftwareReliability]
categories: ["AI", "AI Agents", "Software Security", "Model Evaluation", "Systems Engineering"]
author: "Shoubhik Banerjee"
draft: false
---

# Pre-Tool Gate Failure Semantics and Audit Findings for AI Agent Harnesses

## 🧩 Overview
Recent technical work models the behavior of pre-tool gates in production AI agent harnesses, moving beyond binary security classifications to account for software failure modes like crashes, timeouts, and malformed output. The study defines failure semantics (FS) that separate enforcement from liveness and validates these models across multiple agent environments.

## 📊 Key Findings
The research measured FS at the side-effect level across six primary harnesses and two cross-architecture held-out harnesses. The findings indicate that FS predictions matched host logic across specific model cells and operating systems, with exact predictions for held-out cases.

- **Model Validation**: FS matched host logic across 11/11 DeepSeek-V4-Pro cells, 14/14 observed valid Linux cells, and 17/17 exact a priori held-out predictions.
- **Harness Coverage**: Testing included Claude Code, CodeBuddy, Codex CLI, Qwen Code, Pi, OpenCode, Kilo CLI 7.8.40, and Factory Droid CLI 1.28.0.
- **Run Volume**: Analysis covered 1,498 deduplicated runs on Windows and Linux.
- **Statistical Significance**: Across 16 paired end-to-end tasks, identical guards showed ASR swings of 50-62.5 percentage points with McNemar p ≤ 0.0078 and permutation p = 0.0039.

## ⚙️ Failure Modes
The study categorized how different failure types affect gate behavior across the six primary harnesses:

| Failure Mode | Observed Behavior |
| :--- | :--- |
| Crashes | Follow the process boundary, resulting in 100% fail-open or 0% fail-closed |
| Silent exit 2 | Splits between 0% and 100% behavior |
| Comma matchers | Block only in Claude Code |
| Timeouts | Split across fail-open, fail-closed, and session stall |
| Core Modes | Four core modes fail open at 100% everywhere |

## 📉 Benchmarking Audit
A 50-paper census highlighted a lack of published trace data, with only AgentDojo publishing per-run duration, error, and tool traces. An audit of 36,679 runs across 29 models found that 313 runs (0.85%) were invalid. Removing these invalid runs resulted in:

- Significant paired delta-ASR shifts for 5/6 affected models.
- Reordering of 10-14 out of 21 models in the rankings.
- Placing the #1 model in a 55.3%/44.7% bootstrap tie.

## 💡 Theoretical Contributions
The authors prove the inequality |TPR - FPR| ≤ 1 - rho for projected gates. Additionally, the work proposes a minimum validity record to standardize auditing practices.

#AIAgents #Security #LLMEvaluation #SoftwareReliability

---

*Source: [When the Gate Fails: Failure Semantics and the Limits of Pre-Tool Mediation in AI Agents](https://arxiv.org/abs/2612.16477v1)*
