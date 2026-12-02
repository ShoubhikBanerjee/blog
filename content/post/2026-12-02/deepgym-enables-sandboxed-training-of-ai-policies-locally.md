---
title: "DeepGym enables sandboxed training of AI policies locally"
slug: "deepgym-enables-sandboxed-training-of-ai-policies-locally"
description: "DeepGym, a Python library for teams that build gyms and trace datasets and for researchers who train models on them, runs locally without requiring an account or API key."
date: 2026-12-02T18:13:21+05:30
tags: [DeepGym, AITraining, Sandboxing]
categories: ["AI", "Machine Learning", "AI Safety", "Software Tools", "Reinforcement Learning"]
image: "https://avatars.githubusercontent.com/u/268364248?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# DeepGym enables sandboxed training of AI policies locally

DeepGym, a Python library for teams that build gyms and trace datasets and for researchers who train models on them, runs locally without requiring an account or API key.

## 🔍 Overview
- Provides a framework to create “gyms” and trace dataset interactions.
- Executes each model answer in an isolated sandbox, keeping training data clean.
- Supports built‑in tasks (e.g., the coin‑change quickstart) for quick scoring.

## 🛠️ How it works
- Answers are run in a sandbox provider such as Docker, Apple container, Daytona, Modal or E2B.
- `mode='local'` uses `sandbox‑exec` on macOS or `bwrap` (bubblewrap) on Linux; without these tools local runs are refused unless `DEEPGYM_ALLOW_UNSANDBOXED=1` is set.
- The verifier contacts the answer only through `deepgym_solution` helpers, preventing direct file access.
- During training, policies are untrusted, so all executions happen inside the chosen sandbox.
- A mixed‑environment can route completions to different tasks (SWE‑bench Pro, Terminal‑Bench 2.0, built‑ins) behind a single reward function.

**Sandbox providers**
| Provider | Role |
|----------|------|
| Docker | Training sandbox |
| Apple container | Training sandbox |
| Daytona | Needed for desktop tasks and network‑required benchmarks |
| Modal | Training sandbox |
| E2B | Training sandbox |

## ⚙️ Key details
- Built‑in tasks award a full score of 1.0 only when **every** case passes; a partially correct answer scores 0.
- Partial credit is possible when a verifier returns a numeric reward (e.g., an answer returning -1 passes 3 of 25 cases and receives 0.12).
- The share of passed cases is stored in `r.cases` and contributes to metrics.
- If a sandbox crashes mid‑run, the resulting zero is added to the group baseline, steering the policy away from that answer.
- Outages that cause infrastructure failures are recorded as “no verdict” so the run is excluded from training.
- Before training, DeepGym’s QA attacks each environment with reward‑hacking answers (empty or stubbed) and fails the environment if any earn reward.
- Rewards are forwarded to downstream tools such as verl, TRL, OpenRLHF, Axolotl, or `lm‑evaluation‑harness`; episodes are saved as traces with provenance.

## 🚀 Availability
- Runs locally; no external account or API key needed.
- Linux requires `bubblewrap` to be installed.
- macOS uses `sandbox‑exec`; the answer can still read the shell’s environment variables, and DeepGym warns about variables that look like keys.
- Users start from a template environment that already passes all checks, or they can define a custom environment in code.


#DeepGym #AITraining #Sandboxing

---

*Source: [DeepGym/deepgym](https://github.com/DeepGym/deepgym)*
