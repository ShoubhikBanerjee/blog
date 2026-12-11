---
title: "GUIDE Improves Draft Editing Accuracy on GSM8K Math Problems"
slug: "guide-improves-draft-editing-accuracy-on-gsm8k-math-problems"
description: "A new system called GUIDE was introduced to address errors that propagate in language‑model‑generated math solutions, showing higher accuracy than the previous Speculative Refinement baseline."
date: 2026-12-11T22:18:39+05:30
tags: [AI, MathSolving, GUIDE, SpecRef]
categories: ["AI", "Machine Learning", "Natural Language Processing", "Artificial Intelligence"]
author: "Shoubhik Banerjee"
draft: false
---

# GUIDE Improves Draft Editing Accuracy on GSM8K Math Problems

A new system called GUIDE was introduced to address errors that propagate in language‑model‑generated math solutions, showing higher accuracy than the previous Speculative Refinement baseline.

## 🔍 Overview
- A mistake early in a language model's worked math solution can carry through to the final answer.
- Speculative Refinement (SpecRef), the prior state‑of‑the‑art baseline, hides parts of the draft so a diffusion model can fill them in and repair the solution.
- SpecRef edits every draft and hides most of each one, giving the editor room to make repairs but also putting correct answers at risk.

## 🛠️ How GUIDE Works
- GUIDE keeps the same drafter and editor as SpecRef.
- It adds a language‑model judge that answers two questions: which tokens should the editor rewrite, and which drafts should it edit at all.
- The judge leaves a draft unchanged when it finds no usable wrong line; otherwise it rewrites from that line to the end.
- Learned line routers and a draft gate further reduce breaks relative to SpecRef without calling the judge at inference.

## 📊 Results
- Evaluated on all 1,319 GSM8K test problems.
- Accuracy: GUIDE 62.3% vs SpecRef 55.0% vs entropy baseline 51.6% (same token count per draft).
- Broken correct drafts: GUIDE broke 26 drafts vs 112 for SpecRef.
- On development drafts, giving the editor room to revise steps that depended on the first error led to more repairs.
- Additional code experiments examined how selective masking affects programs that already pass their tests.

| Model   | Accuracy | Broken Correct Drafts |
|---------|----------|-----------------------|
| GUIDE   | 62.3%    | 26                    |
| SpecRef | 55.0%    | 112                   |
| Entropy | 51.6%    | -                     |

#AI #MathSolving #GUIDE #SpecRef

---

*Source: [GUIDE: Error-Guided Masking for Diffusion Refinement of Autoregressive Drafts](https://arxiv.org/abs/2612.16051v1)*
