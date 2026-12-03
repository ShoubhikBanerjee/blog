---
title: "Researchers Introduce PULSE for Persona-Guided Pacifist Counterspeech Generation"
slug: "researchers-introduce-pulse-for-persona-guided-pacifist-counterspeech-generation"
description: "On December 2, 2026, researchers introduced PeaceCONAN and PULSE, a new corpus and framework designed to generate online counterspeech guided by the pacifist philosophies of Mahatma Gandhi and Nelson..."
date: 2026-12-03T12:14:01+05:30
tags: [NLP, Counterspeech, DiffusionModels, AISafety]
categories: ["AI", "Natural Language Processing", "Artificial Intelligence", "AI Safety"]
author: "Shoubhik Banerjee"
draft: false
---

# Researchers Introduce PULSE for Persona-Guided Pacifist Counterspeech Generation

On December 2, 2026, researchers introduced PeaceCONAN and PULSE, a new corpus and framework designed to generate online counterspeech guided by the pacifist philosophies of Mahatma Gandhi and Nelson Mandela. While existing counterspeech generators often produce generic responses or condition on broad socio-pragmatic intents and emotions, this new development enables persona-guided counterspeech generation by learning from influential philosophical personas.

## 🔍 Overview

The researchers introduced two key resources:
* **PeaceCONAN**: A corpus of 9,792 counterspeech instances grounded in the pacifist philosophies of Gandhi and Mandela.
* **PULSE**: A persona-guided discrete diffusion framework for counterspeech generation.

## 🧩 How it works

PULSE utilizes a persona-guided discrete stochastic process through a two-phase pipeline:
* **Stylistic Representations**: The framework learns persona-specific stylistic representations through vector quantization.
* **Feature Fusion**: It fuses these representations with contextual features using a Continuous-Time Markov Chain formulation.
* **Reverse Diffusion**: The learned latent style codes guide the reverse diffusion process by dynamically modulating token-level transition rates.

## 📊 Performance and evaluation

In extensive experiments, PULSE demonstrated significant improvements over existing models:
* Outperformed 36 baselines.
* Improved ROUGE-1 and BERTScore by approximately 3 points.
* Improved ROUGE-2 and cosine similarity by approximately 2 points.
* Human evaluations indicated strong perceived persona fidelity, fluency, and argumentative effectiveness.

## 💡 Why it matters

These findings suggest that combining a persona-specific rhetorical style with contextual generation can produce more contextually relevant and rhetorically compelling counterspeech. This addresses the limitations of previous generators that overlook specific philosophical rhetorical strategies.

#NLP #Counterspeech #DiffusionModels #AISafety

---

*Source: [Counter with peace! Persona-guided Discrete Stochastic Processes for Conditioned Counterspeech Generation](https://arxiv.org/abs/2612.03629v1)*
