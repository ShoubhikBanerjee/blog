---
title: "AI Funding, Post-Quantum Urgency, and New Model Benchmarks"
slug: "ai-funding-post-quantum-urgency-and-new-model-benchmarks"
description: "This update covers major funding rounds for Cognition and Baseten, the joint industry endorsement of US government post-quantum cryptography guidance, and benchmark results for new open and frontier..."
date: 2026-12-04T12:07:14+05:30
tags: [AIFunding, PostQuantum, LargeLanguageModels, Benchmarks, Cognition, Baseten]
categories: ["AI", "AI Funding", "Cryptographic Security", "AI Agents", "Model Benchmarks"]
image: "https://latent.space/og/card/post/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/b32c0d961e849d045efb2fec6b17b58e76899c85964531a9b4169d5bfe3ab71d.png"
author: "Shoubhik Banerjee"
draft: false
---

# AI Funding, Post-Quantum Urgency, and New Model Benchmarks

This update covers major funding rounds for Cognition and Baseten, the joint industry endorsement of US government post-quantum cryptography guidance, and benchmark results for new open and frontier models.

## 💰 Funding Rounds
* Cognition raised more than $3B at a $78B valuation, up from its $48B valuation in September.
* Baseten raised $3B at a $30B valuation in two tranches, with Canva, Coinbase, Datadog, HubSpot, and Cognition as named customers.
* Cognition’s annualized revenue run rate grew from nearly $900M to over $1.4B, while daily merged Devin PRs rose by 95%.
* Baseten reports its annualized run rate tripled since its last raise, with net dollar retention exceeding 400% over the past year.

## 🔍 Post-Quantum Cryptography
* Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle jointly endorsed US government guidance urging organizations to move to NIST PQC algorithms “as soon as possible.”
* Cloudflare CEO Matthew Prince said the company was “briefed on something” that is “a big deal” and later told users to “assume anything that uses RSA or Elliptic Curve cryptography is affected.”
* Cloudflare moved its full post-quantum switch from 2029 to 2027, citing AI-accelerated research.
* The FT reports the findings “did not compromise RSA-2048” but suggest AI could attack other deployed schemes sooner than expected.
* Yehuda Lindell notes the disclosed weaknesses appear classical rather than quantum, stating that nothing is breakable today and making it “a work and get moving today scenario.”
* Sebastian Raschka notes that open models lag the frontier by about 6 months, which may buy migration time.
* Developers circulated a hybrid PQ SSH key command (`ssh-keygen -t mldsa44-ed25519`) and an agent prompt for auditing RSA, ECC, SHA-1, and AES-128 usage.

## 🧩 New Models and Benchmarks

### MiniMax M4
* Architecture: 2.74T total parameters, 66B active parameters, 1M context length.
* Pricing: $0.80 per million input tokens, $3.10 per million output tokens, and $0.05 for cache reads at 100 TPS.
* Sparse attention selects 128 of 65,536 KV blocks at 1M tokens, which is about 0.2% of total blocks.
* Performance: Serves 1,589 tok/s per chip on Huawei Ascend 950DT, which has 0.5× GB300’s HBM and 0.13× its FP4 compute.
* Rankings: Ranks #1 open on the Vals Index, 0.8 points above Kimi K3.1 Pro. It is also #1 open on Arena’s Agent Index at 1194 with a $0.35 median cost per task, and ranks at 1731 on WebDev.
* Limitations: Resolves only 12% of legal tasks despite 93% rubric-criteria pass rates.

### Amazon's Model
* Architecture: 1.1T total parameters, 55B active parameters, and 1M context.
* Pricing & Performance: Priced at $1 per million input tokens and $3 per million output tokens on Bedrock, running at 400 tok/s or 2,200 tok/s in Turbo preview.

### Step 5 & MiniCPM5
* Step 5: A 600B MoE with 27B active parameters, 1M context, and vision capabilities, available on Together. It reportedly finished pretraining with no rollbacks across 100K+ iterations, with no scores currently given.
* MiniCPM5-15B-A2.5B: Scores 11 on the AA Index, the best open model with under 4B active parameters.

![figure](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/1981b450-83a5-402c-b39c-b1d957f3aec9/cognition-baseten-funding.png?t=1796360025)

#AIFunding #PostQuantum #LargeLanguageModels #Benchmarks #Cognition #Baseten

---

*Source: [Bots drive Cognition to $78B, Baseten at $30B — Bots are Hot! — Latent Space](https://latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/)*
