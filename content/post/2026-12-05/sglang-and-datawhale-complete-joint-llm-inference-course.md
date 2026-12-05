---
title: "SGLang and Datawhale Complete Joint LLM Inference Course"
slug: "sglang-and-datawhale-complete-joint-llm-inference-course"
description: "The official joint course on Large Language Model (LLM) inference by SGLang and Datawhale has reached completion status. The project, launched in collaboration with RadixArk (the company founded by..."
date: 2026-12-05T18:06:40+05:30
tags: [SGLang, LLMInference, OpenSource, Datawhale, AIEngineering]
categories: ["AI", "Machine Learning", "Natural Language Processing", "Software Development", "Computer Science Education"]
image: "https://avatars.githubusercontent.com/u/46047812?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# SGLang and Datawhale Complete Joint LLM Inference Course

The official joint course on Large Language Model (LLM) inference by SGLang and Datawhale has reached completion status. The project, launched in collaboration with RadixArk (the company founded by the SGLang team), provides a comprehensive curriculum for understanding inference engines and contributing to open-source code. All written chapters, from Part 0 through Part IV, are now complete in both English and Chinese.

## 🔍 Overview
The curriculum addresses the shift in large models from a training race to an inference race. As applications scale, inference cost and latency have become significant bottlenecks, where an optimized inference engine can serve multiple times more requests on the same hardware. The course is designed to guide learners from foundational concepts to advanced open-source contribution.

## 🧩 Course Structure
The learning path is divided into three distinct phases:
*   **Foundations:** Explains core inference questions including the existence of KV Cache, the difference between prefill and decode, and the definitions of compute-bound and memory-bound tasks.
*   **Implementation:** Guides learners to build a "mini-sglang" engine from scratch, sequentially adding forward passes, generation, KV Cache, HTTP serving, Continuous Batching, Paged KV Cache, and RadixAttention.
*   **Advanced Analysis and Contribution:** Examines the implementation of cutting-edge optimizations in the real SGLang source code and demonstrates the process for submitting pull requests.

## ⚙️ Technical Details and Prerequisites
The curriculum covers specific topics including quantization, hierarchical caching, DP Attention, EP, PP, and Prefill-Decode disaggregation. Learners are also introduced to profiling and trace analysis as part of the open-source workflow.

| Requirement | Details |
| :--- | :--- |
| **Python** | Fluent proficiency and basic software engineering habits |
| **Deep Learning** | Familiarity with PyTorch and neural network fundamentals |
| **Math** | Linear algebra and probability; understanding of matrix multiplication and attention |
| **GPU Programming** | Optional; CUDA basics are helpful but not required |

## 🚀 Availability and Hardware
*   **Languages:** The course is available in both English and Chinese.
*   **Video Series:** The companion video series is scheduled for completion by the end of November 2026, with releases on YouTube and Bilibili.
*   **Hardware:** Part I requires no GPU. While much of Part II can be debugged on CPU, full implementation and performance testing are best performed on a GPU, including cloud-based options.

#SGLang #LLMInference #OpenSource #Datawhale #AIEngineering

---

*Source: [datawhalechina/zero-to-sglang](https://github.com/datawhalechina/zero-to-sglang)*
