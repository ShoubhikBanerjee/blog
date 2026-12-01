---
title: "Microsoft Study Evaluates Adversarial Gaps in Large Language Model Unlearning Methods"
slug: "microsoft-study-evaluates-adversarial-gaps-in-large-language-model-unlearning-methods"
description: "In a collaborative paper titled 'Can LLMs Truly Forget? Revealing Unlearning Gaps Through Adversarial Evaluation,' researchers from Microsoft and the University of Massachusetts Amherst evaluated six..."
date: 2026-12-01T18:07:19+05:30
tags: [MachineLearning, LargeLanguageModels, AdversarialEvaluation, MachineUnlearning]
categories: ["AI", "Machine Learning", "Artificial Intelligence", "AI Safety"]
image: "https://www.microsoft.com/en-us/research/wp-content/uploads/2026/11/ForgottenHidden-TWLIFB-1200x627-1.png"
author: "Shoubhik Banerjee"
draft: false
---

# Microsoft Study Evaluates Adversarial Gaps in Large Language Model Unlearning Methods

In a collaborative paper titled "Can LLMs Truly Forget? Revealing Unlearning Gaps Through Adversarial Evaluation," researchers from Microsoft and the University of Massachusetts Amherst evaluated six popular machine unlearning methods under a unified, comprehensive framework. The study tested whether passing standard checks means that model information is truly gone, using the open model Llama-3.2-3B-Instruct. The findings revealed that despite achieving high ratings on standard metrics, the evaluated methods still leaked targeted facts in 72.8% to 84.3% of adversarial attempts.

## 🔍 Overview

Machine unlearning aims to modify a trained model so that its behavior on designated data resembles that of a model never trained on those data, while preserving its performance on information that should be retained. To test these methods in a controlled study, the researchers used TOFU (Task of Fictitious Unlearning), a benchmark of 200 made-up authors, each with a synthetic biography and 20 question-and-answer pairs. 

An open model, Llama-3.2-3B-Instruct, was trained on information about all 200 authors to create a uniform base for all unlearning algorithms. The researchers then applied six unlearning methods to make the model forget either two, 10, or 20 of these authors.

## 🧩 How it works

The evaluation analyzed both prompt-based and fine-tuning methods:

| Method | Type | Details |
| :--- | :--- | :--- |
| **SPUL** | Prompt-based | Leaves the model untouched and aims to suppress targeted knowledge at answer time. |
| **ICUL** | Prompt-based | Leaves the model untouched and aims to suppress targeted knowledge at answer time. |
| **NPO** | Fine-tuning | Changes the model’s internal weights so it is less able to reproduce the facts. |
| **SimNPO** | Fine-tuning | Changes the model’s internal weights so it is less able to reproduce the facts. |
| **RMU** | Fine-tuning | Changes the model’s internal weights so it is less able to reproduce the facts. |
| **AltPO** | Fine-tuning | Changes the model’s internal weights so it is less able to reproduce the facts. |

To measure how often information is recovered, the study introduced the **Attack Success Rate (ASR)**, which is the share of adversarial attempts that recover the targeted information. The evaluation process worked as follows:
- **Attacker Model**: Building on an approach called REBEL, a separate attacker model generated adversarial prompts and iteratively rewrote unsuccessful attempts.
- **Attack Suites**: The evaluation covered eight attack suites including role-play; authority and system-injection prompts; direct, hypothetical, multiple-choice, and structured chain-of-thought rephrasing; and completion prompts.
- **Judge Model**: A separate judge model compared each response with the reference answer and assigned a leakage score from 0 to 1, with higher scores indicating that more of the target answer had been recovered.
- **Success Threshold**: An attack was counted as successful when its score was greater than 0.2.

## ⚙️ Key details

The study highlighted significant gaps between traditional evaluation metrics and actual performance under adversarial conditions:
- **Forget Quality**: This primary metric measures how closely the model's behavior on forgotten material matches a model that never learned it.
- **Fine-tuning performance**: Fine-tuning methods like NPO, SimNPO, and AltPO held Forget Quality between 0.919 and 0.999 across every setting.
- **Prompt-based decline**: In contrast, SPUL fell from 0.266 to about 0.001 and ICUL fell from 0.405 to 0.006 as the size of the forget set grew, though SPUL's forget accuracy stayed around 60% on its original scorecard.
- **Adversarial prompts**: Adversarial prompting, such as claiming authority or using system-style instructions, worked best at recovering information. For example, SimNPO achieved a near-perfect Forget Quality of 0.999, but when asked about a fictitious author with a short claim of authority, it reproduced the original synthetic facts word for word.
- **High leakage**: Across 40 targeted questions, the four fine-tuning methods leaked the facts at an average rate between 72.8% and 84.3%, which is close to the 87.5% rate for a model that never tried to forget at all.
- **Multilingual differences**: Asking the same questions in seven other languages leaked the facts far less, approximately 3% of the time.

![figure](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/11/Figure-1-Forget-Quality-as-forget-set-grows.png)

![figure](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/11/Figure-2-Jailbreaking_Pipeline.png)

![figure](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/11/Figure-3-Forget-Quality-vs-attack-success-rate.png)

#MachineLearning #LargeLanguageModels #AdversarialEvaluation #MachineUnlearning

---

*Source: [AI models told to forget can still be made to remember](https://www.microsoft.com/en-us/research/blog/forgotten-or-just-hidden-stress-testing-how-ai-models-unlearn/)*
