---
title: "Amazon Releases Ergo Model; Anthropic Publishes Lattice Cryptography Research"
slug: "amazon-releases-ergo-model-anthropic-publishes-lattice-cryptography-research"
description: "Amazon released its first open-weights model, Ergo, while Anthropic published four theoretical papers on lattice cryptography. The model competes with the current Open Weights leader, and the..."
date: 2026-12-02T12:12:24+05:30
tags: [Amazon, Anthropic, OpenWeights, Cryptography, QuantumComputing]
categories: ["AI", "Large Language Models", "Cryptography", "Quantum Computing", "Model Architecture"]
image: "https://latent.space/og/card/post/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/6518cdd9e86822d3836695b898e1352e0feadb4f3a51039868270a0c2a1bd684.png"
author: "Shoubhik Banerjee"
draft: false
---

# Amazon Releases Ergo Model; Anthropic Publishes Lattice Cryptography Research

Amazon released its first open-weights model, Ergo, while Anthropic published four theoretical papers on lattice cryptography. The model competes with the current Open Weights leader, and the cryptography findings lower long-term confidence in structured lattices.

## 🧩 Amazon Ergo Model

Amazon released Ergo, a 1.1T-parameter Mixture of Experts (MoE) model with 55B active parameters and a 1M token context window. The model is aimed at software engineering and agents.

- **Performance**: Artificial Analysis scored it 38 on its Intelligence Index, seven points ahead of Inkling 2 Small and the highest among US open-weights models in its comparison. It ranks just behind Kimi K3.1 Pro.
- **Benchmarking**: Ergo scores 74.2% on DeepSWE, ahead of Opus 5.5 (71.3%) and GPT-6 Astra (71.2%).
- **Efficiency**: It matches GPT-6.1 Terra at medium reasoning on the overall index, using about 139K output tokens per task (including reasoning tokens) compared with about 11K for Terra.
- **Formats**: Weights ship in BF16, MXFP8, and MXFP4, including a DSpark draft model.

## ⚙️ Availability and Performance

AWS advertises specific throughput and pricing for Ergo on Bedrock and Trainium hardware.

- **Standard**: More than 400 output tokens per second on Trainium3 at $1 per million input tokens and $3 per million output tokens.
- **Turbo Preview**: A limited preview advertises 2,200 output tokens per second on Trainium3SR, described as a new disaggregated inference setup using an SRAM-based chip that may or may not be Cerebras.
- **Community Benchmarks**: vLLM reports 301.9 tok/s/user at batch size 1 on GB300 with Day-0 LoRA RL. SGLang reports a 76K tok/s/GPU recipe on Vera Rubin.
- **Licensing**: A separate agreement is required to offer Ergo through a model-as-a-service business where the operator and affiliates exceed $20M in aggregate gross revenue over 12 months. Safety circumvention is restricted.

## 🔒 Anthropic Lattice Cryptography

Anthropic published four theoretical papers on lattice cryptography, with results found using unreleased Claude models.

- **Attack on Module-LWE**: A quantum algorithm attacks Module-LWE, the problem underlying ML-KEM and ML-DSA, asymptotically faster than known methods. This applies only at key sizes far larger than those used in practice; for deployed parameters, it remains "dramatically slower" than existing attacks.
- **Impact**: Anthropic says it tested extensions of the attack against deployed schemes and found no practical threat, still regarding ML-KEM and ML-DSA as strong. However, the results lower its long-term confidence in structured lattices. The other three papers raise its confidence in unstructured lattices.
- **External Reaction**: The Cryptography Incident Review Group describes the attack as "galactic" and notes it needs a large quantum computer and enormous computation. @ElliotGlazer calls it "more of a TCS breakthrough than a cryptography one." Lifshitz recommends crypto-agile post-quantum migration, ideally with fallbacks built on different mathematics, such as hash-based SLH-DSA or code-based HQC.
- **OpenAI Policy**: OpenAI research chief Mark Chen reportedly told staff on Nov. 12 to stop prompting models on factoring, discrete logs, lattices, and SAT. That work is now reportedly need-to-know, over fears a breakthrough could "melt the internet".

#Amazon #Anthropic #OpenWeights #Cryptography #QuantumComputing

---

*Source: [Amazon Ergo 1.1T-A55B: new US Open Weights Leader... beating Thinky? — Latent Space](https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/)*
