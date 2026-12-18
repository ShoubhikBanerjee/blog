---
title: "Runtime Framework Mitigates LLM and Game Resource Contention on Smartphones"
slug: "runtime-framework-mitigates-llm-and-game-resource-contention-on-smartphones"
description: "A new runtime framework has been introduced that dynamically adjusts LLM GPU and KV cache usage to reduce contention with other GPU-using applications on smartphones.\n\n## 🔍 Overview\n- LLM..."
date: 2026-12-18T22:09:11+05:30
tags: [AI, MobileML, LLM, Runtime, GPU]
categories: ["AI", "Machine Learning", "AI on Mobile", "Runtime Systems", "Computer Architecture"]
author: "Shoubhik Banerjee"
draft: false
---

# Runtime Framework Mitigates LLM and Game Resource Contention on Smartphones

A new runtime framework has been introduced that dynamically adjusts LLM GPU and KV cache usage to reduce contention with other GPU-using applications on smartphones.\n\n## 🔍 Overview\n- LLM inference runs on smartphones alongside games, cameras, and computer vision pipelines, all competing for compute, memory, and thermal headroom.\n- Existing inference engines rely on fixed policies and are unaware of co-runners.\n- The new framework dynamically changes the LLM's GPU and KV cache usage to mitigate contention.\n\n## 🧩 How it Works\n- A Quality Cost Function (QCF) predicts the quality retained at runtime.\n- The framework selects a compression policy based on the QCF.\n- QCF gating refuses compression when severe quality loss is predicted, even with the best policy.\n\n## ⚙️ Key Details\n- On a Galaxy S25 running Qwen2.5-1.5B with a 3‑D game, the game's frame rate drops from 90 FPS to as low as 28 FPS and LLM decode latency increases by 3.5×.\n- Using the framework, the game frame rate stays at 95.6 % or more of its standalone level; the competing engine drops to 41.9 % at an 8K context.\n- Under memory‑pressure scenarios that would normally cause an OS‑initiated process termination, the framework prevents out‑of‑memory (OOM) terminations.\n- With an overhead of at most 0.5 % of decode time, QCF retains at least 91 % of the best policy’s accuracy across all evaluated models and benchmarks, while a static policy can retain as little as 3 % in the worst case.\n- QCF gating with a threshold of 0.20 refuses compression for 26 % of requests (83 % on BFCL) and improves accuracy by 12.1 pp on average (48.1 pp on BFCL).\n\n## 💡 Why it Matters\n- The framework reduces performance impact on mobile applications.\n- It preserves LLM accuracy with minimal overhead.\n- It improves system stability by preventing OOM terminations.

#AI #MobileML #LLM #Runtime #GPU

---

*Source: [Contention-Aware On-Device LLM Inference with Quality-Predicted KV Cache Compression](https://arxiv.org/abs/2612.27983v1)*
