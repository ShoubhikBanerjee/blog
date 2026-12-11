---
title: "LLM Agent Automates Systematic Epidemiology Reviews in Hours"
slug: "llm-agent-automates-systematic-epidemiology-reviews-in-hours"
description: "EpiParamAgent, a large language model (LLM)-based agent, was developed to automate the systematic review workflow for estimating epidemiological parameters, completing the process from query to final..."
date: 2026-12-11T12:10:48+05:30
tags: [AIAgents, Epidemiology, LLMs, PublicHealth]
categories: ["AI", "Artificial Intelligence", "Public Health", "Data Analysis"]
author: "Shoubhik Banerjee"
draft: false
---

# LLM Agent Automates Systematic Epidemiology Reviews in Hours

EpiParamAgent, a large language model (LLM)-based agent, was developed to automate the systematic review workflow for estimating epidemiological parameters, completing the process from query to final estimation without human intervention.

## 🧩 How it works
The agent automates the entire systematic review workflow, starting from a user-specified Boolean query and concluding with final parameter estimation. It is designed to handle the labor-intensive and time-consuming nature of synthesizing parameters like the serial interval, reproduction number, and fatality rate, allowing the process to complete within hours.

## 📊 Evaluation metrics
The tool was evaluated on 22 published systematic reviews covering COVID-19 and mpox, which collectively comprised 12,758 records. The parameter estimates produced by EpiParamAgent closely matched those reported in the source reviews. The mean absolute errors observed were:

| Parameter | COVID-19 | mpox |
| :--- | :--- | :--- |
| Serial interval | 0.19 days | 1.20 days |
| Reproduction number | 0.47 | 0.02 |
| Fatality rate | 0.54 percentage points | 1.54 percentage points |

## ⚙️ Key details
- The agent identified most studies included in the source reviews while substantially reducing the screening workload.
- Parameter estimates improved further when the agent was supplied with the source-review study sets.
- The system allows experts to focus on domain-specific judgment, interpretation, and validation rather than the mechanical aspects of evidence synthesis.

## 💡 Why it matters
Timely estimates of epidemiological parameters are critical for informing public health decisions, particularly during disease outbreaks. By enabling continuously updated evidence synthesis, LLM-based agents can streamline the integration of new data for public health decision-making.

#AIAgents #Epidemiology #LLMs #PublicHealth

---

*Source: [EpiParamAgent: Automating Systematic Reviews of Epidemiological Parameters](https://arxiv.org/abs/2612.16120v1)*
