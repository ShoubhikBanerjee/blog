---
title: "New Benchmark Tests If AI Agents Can Infer Rules From Experience"
slug: "new-benchmark-tests-if-ai-agents-can-infer-rules-from-experience"
description: "A new benchmark called ExperienceReaderBench (ERB) has been introduced to evaluate whether language agents can effectively reuse recorded experience instead of being retrained. The benchmark..."
date: 2026-12-11T18:15:43+05:30
tags: [AIAgents, LLMEvaluation, MachineLearning, Benchmarking, ExperienceReaderBench]
categories: ["AI", "Machine Learning", "AI Agents", "Evaluation", "Natural Language Processing"]
author: "Shoubhik Banerjee"
draft: false
---

# New Benchmark Tests If AI Agents Can Infer Rules From Experience

A new benchmark called ExperienceReaderBench (ERB) has been introduced to evaluate whether language agents can effectively reuse recorded experience instead of being retrained. The benchmark specifically isolates a scenario where an agent has access to relevant experience but fails to infer the underlying rules needed to take the correct action.

## 🔍 The Problem
Current evaluation methods, such as end-to-end scores, often fail to distinguish between an agent lacking the right experience and an agent that failed to use it. ERB focuses on the second case: determining if a model can take the implied action when given relevant experience. Since experience typically records specific cases rather than explicit rules, the model must infer the rule and judge its applicability to the situation.

## 📊 Benchmark Details
ERB consists of 384 pairs of situations drawn from 128 fictional teams. These scenarios differ by a single detail, such as who sent a request, requiring different actions under a local rule. Without access to memory, no model run solved more than 4.2% of these pairs.

## ⚙️ Key Findings
Researchers tested fourteen models by providing them with the same rules formatted as cases, explicit rules, principles, or summaries. The results revealed that the ability to follow a rule does not guarantee the ability to infer it:

* **GPT-5.2 Performance:** The model solved 78.9% of pairs when given the explicit rule but only 34.6% when given the cases. At its highest reasoning effort, its accuracy with cases was 32.3%.
* **Model Variance:** Models that perform equally well at following explicit rules can differ by up to 38 points when dealing with facts and principles.
* **Context Dependence:** When the relevant cases were explicitly selected for the models, the best performers solved over 90% of pairs.
* **Summary Limitations:** None of the models exceeded 82.6% accuracy with team-wide principles or 65.6% with a team summary.
* **Framing Impact:** Labeling a rule as "verified policy" rather than "experience" changed accuracy by up to 20 points.

#AIAgents #LLMEvaluation #MachineLearning #Benchmarking #ExperienceReaderBench

---

*Source: [ExperienceReaderBench: Diagnosing Whether Language Models Can Apply Supplied Experience](https://arxiv.org/abs/2612.16090v1)*
