---
title: "Budget-Conditioned Operator Scheduling for Language Model Program Search"
slug: "budget-conditioned-operator-scheduling-for-language-model-program-search"
description: "A new receding-horizon policy called Budget-Conditioned Operator Scheduling (BCOS) has been introduced for language model program search, designed to select operators while preserving sufficient..."
date: 2026-12-10T18:17:30+05:30
tags: [BCOS, ProgramSearch, LLM, ResourceManagement, ReinforcementLearning]
categories: ["AI", "Machine Learning", "Large Language Models", "Algorithms", "AI Systems"]
author: "Shoubhik Banerjee"
draft: false
---

# Budget-Conditioned Operator Scheduling for Language Model Program Search

A new receding-horizon policy called Budget-Conditioned Operator Scheduling (BCOS) has been introduced for language model program search, designed to select operators while preserving sufficient budget to utilize any feedback obtained during test-time.

## 🔍 Overview
BCOS fits paired operator transitions on development problems and applies the same terminal public-score objective at each node of a token- and request-constrained tree. The method is intended to manage resource constraints more effectively than one-step policies or standard bandit algorithms like LinUCB.

## 🧩 How it works
The policy operates under specific constraints regarding prompt reservations and token usage:
- A test-time program search policy must choose an operator while preserving enough budget to use any feedback it obtains.
- Repair and mutation operators required larger prompt reservations than fresh sampling in a controlled development probe.
- A preliminary experiment confirmed that these reservations can terminate search even when candidate slots remain.

## ⚙️ Key details
Experimental comparisons were conducted against a one-step policy sharing the same transition model and LinUCB from identical valid, unlocked prefixes:
- In the original DeepSeek pooled comparison across 75 complete paired problems, three-step BCOS passed 28 instances, the matched one-step policy passed 31, and LinUCB passed 29.
- The difference against the matched one-step policy was -4.0 percentage points, with a 95% confidence interval of [-13.3, +4.0].
- Replacing 42 transport-affected blocks with their 75-second repeats in a fault-selected sensitivity analysis changed the difference to -10.7 points.
- In a separate Qwen4-35B-A3B pilot, two tight-budget draws from the same prefixes resulted in a task-clustered difference of -3.3 percentage points against the matched one-step policy, with a 95% confidence interval of [-9.9, +3.3].
- Neither generator study established a reliable hidden-test gain from three-step planning.

## 📊 Historical Audit
An independent audit of 76 public-score locks revealed specific efficiency metrics:
- 51 of the 76 locks passed the official tests.
- Stopping at the lock point would save 43.4% of accounted tokens.
- An independent suffix oracle recovered four of the 25 locked failures, raising the total passes from 51 to 55 out of 76.

#BCOS #ProgramSearch #LLM #ResourceManagement #ReinforcementLearning

---

*Source: [Budget-Conditioned Operator Scheduling for Language Model Program Search](https://arxiv.org/abs/2612.14209v1)*
