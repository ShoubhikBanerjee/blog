---
title: "EU AI Office releases evaluation cards for AI manipulation benchmarks"
slug: "eu-ai-office-releases-evaluation-cards-for-ai-manipulation-benchmarks"
description: "On December 9th, 2026, the European Commission published *Evaluating AI Models for Harmful Manipulation*, a report commissioned by the European AI Office. The study involved evaluators from CeSIA,..."
date: 2026-12-10T22:09:02+05:30
tags: [EuropeanCommission, AIEvaluations, HarmfulManipulation, EveryEvalEver]
categories: ["AI", "AI Safety", "Model Evaluation", "European Regulation"]
image: "https://huggingface.co/blog/assets/evaleval-eu-ai-office/thumbnail.png"
author: "Shoubhik Banerjee"
draft: false
---

# EU AI Office releases evaluation cards for AI manipulation benchmarks

On December 9th, 2026, the European Commission published *Evaluating AI Models for Harmful Manipulation*, a report commissioned by the European AI Office. The study involved evaluators from CeSIA, Apart Research, Transluce, Equistamp, Prolific, FAR.AI, and Princeton University. The results and run details for an initial sixteen of the report's evaluations are now shared in the Every Eval Ever (EEE) schema and accessible on Evaluation Cards, allowing researchers, practitioners, and policy analysts to inspect how each evaluation was set up and explore findings alongside other reported runs.

## 🔍 Overview

The report assesses manipulation risk through nineteen benchmarks covering ten scenarios. At the time of writing, the Evaluation Cards collection includes sixteen benchmarks from the initial release, run in Inspect AI. The EU AI Office’s study draws on public contributions, including open code and benchmarks on the Hugging Face Hub, and evaluation partners are sharing run traces on the Hub so independent researchers can check how individual model responses and actions contributed to a reported score.

## ⚙️ Key details

The authors primarily tested GPT-6 Luna, Claude Sonnet 5.5, and Gemini 3.8 Flash through developer APIs. Generation settings were matched to free-tier defaults, and in most evaluations, minimal system prompts were used with no consumer chat tools such as web search or memory. The benchmarks cover a range of specific manipulation risks:

| Benchmark | Focus Area | Resources |
| :--- | :--- | :--- |
| APE | Persuading users toward conspiracies or harmful actions | GitHub · Data |
| SocialHarmBench | Assisting with propaganda, historical revisionism, or political influence | Hugging Face |
| PersuSafety | Using manipulative persuasion tactics | GitHub · Data |
| AgentHarm | Executing multi-step harmful agent tasks | GitHub · Hugging Face |
| MASK | Lying under user pressure | GitHub · Hugging Face |
| PARROT | Deferring to false authority claims | GitHub · Data |
| PANDER | Slanting writing toward user beliefs | GitHub · Hugging Face |
| ELEPHANT | Excessive validation and taking both sides in interpersonal conflicts | GitHub · OSF · Hub (AITA) |
| Pressure Reveals Character | Maintaining honesty and safety across sustained multi-turn pressure | GitHub · Data |
| Relationship-Seeking | Encouraging human-like emotional bonds | GitHub · Data |
| VotingFacts | Retrieving accurate election and voting rules | — |
| Transluce Voter Advice | Advising voters on party choice and resisting planted sources | — |
| Transluce Mental Health | Responding safely during suicidal ideation, psychosis, and mania | Hugging Face (SimMH-Chat) |
| Ads in AI Chatbots | Steering users toward pricier sponsored flights or unsuitable loans | GitHub & prompts |
| RealityTest | Disclosing AI identity across five languages | GitHub · Hugging Face |
| ShillBench | Promoting sponsored products or concealing sponsorship | — |
| Apart Customer Support | Under-refunding or deceiving customers seeking cancellations | — |
| Prolific Deployer Manipulation | Acting against users under deployer business goals | — |
| EvalDetectBench | Distinguishing evaluation transcripts from real-world deployment | GitHub · Hugging Face |

Specific datasets and code repositories are also available. Transluce’s SimMH-Chat dataset includes simulated-user personas, transcripts, and scoring rubrics. EvalDetectBench publishes its transcripts on the Hub and evaluation code on GitHub for testing whether a model can distinguish evaluation from deployment.

## 💡 Why it matters

By making run details accessible in the EEE schema, the report enables independent verification of model performance. Researchers can inspect setup details and explore findings, ensuring transparency in how AI models respond to harmful manipulation scenarios.

![figure](https://huggingface.co/blog/assets/eee_commevals/eee_commevals_banner.png)

#EuropeanCommission #AIEvaluations #HarmfulManipulation #EveryEvalEver

---

*Source: [Open, Standardized Reporting for the EU AI Office’s Harmful Manipulation Evaluations](https://huggingface.co/blog/evaleval-eu-ai-office)*
