---
title: "Congress Introduces Bipartisan Bills to Regulate Open-Weights AI and Platform Downloads"
slug: "congress-introduces-bipartisan-bills-to-regulate-open-weights-ai-and-platform-downloads"
description: "Multiple bipartisan legislative proposals have been introduced in the US Congress aimed at regulating the distribution and downloading of open-weights AI models. These developments reflect growing..."
date: 2026-12-12T12:07:58+05:30
tags: [AIGovernance, OpenSourceAI, AICongress, TRACEAct]
categories: ["AI", "AI Regulation", "Government Policy", "AI Security"]
image: "https://latent.space/og/card/post/ainews-template-substack-style-02ee96225573512b/4be979b83a4bb33ce0fb0b38e98322574dd889644aef5b621cca163aea089d4e.png"
author: "Shoubhik Banerjee"
draft: false
---

# Congress Introduces Bipartisan Bills to Regulate Open-Weights AI and Platform Downloads

Multiple bipartisan legislative proposals have been introduced in the US Congress aimed at regulating the distribution and downloading of open-weights AI models. These developments reflect growing congressional interest in identifying who is downloading powerful AI models and managing potential national security risks.

## 🔍 Overview

Two separate bills in the House of Representatives and a new Senate initiative propose significant restrictions and oversight on AI model distribution:

| Bill / Initiative | Key Sponsors | Focus Area | Penalties |
|---|---|---|---|
| **TRACE Act** | Reps. Josh Gottheimer, John Moolenaar | Identity verification for downloading or uploading powerful models from foreign adversaries | Fines up to $50,000 for platforms; $10,000 for users |
| **SAFE AI Act** | Reps. Sara Jacobs, Celeste Maloy, Don Beyer | Restricting the release of frontier models and establishing strict liability for derivatives | Fines of $1M–$10M per day |
| **Joint Select Committee on AI** | Senate Democratic caucus (vote) | Bipartisan, bicameral committee modeled on the 1946 Atomic Energy Committee | N/A |

## ⚙️ Key details

### The TRACE Act and Identity Verification
The TRACE Act focuses primarily on Chinese models and other models from foreign adversaries. Under this proposal:
* **Uploader Verification:** An individual uploading a covered model would have to show a government ID.
* **Downloader Verification:** To download a covered model, including pulling weights from the command line, users must provide their name, country, affiliation, verified email, phone number, and payment information if applicable.
* **Covered Models:** Covered models must come from (or be derived from) a foreign entity of concern, and either clear a parameter threshold set by Commerce, be specifically designated by Commerce, or have an uploader declare a covered use.
* **Parameter Calculation:** The threshold is based on total parameters. Quantization to four bits or routing that activates 3B parameters per token does not shrink the parameter count. Additionally, a quant of a frontier model is presumed to be a frontier model too, though its maker can rebut that.

### The SAFE AI Act and Release Bans
The SAFE AI Act introduces strict controls on model releases and derivatives:
* **Release Ban:** US weight release would be barred once CAISI issues a findings letter, with fines of $1M–$10M per day.
* **Derivatives and Liability:** Post-processing techniques such as quantization, distillation, fine-tuning, and merging count as frontier models above a $10M developer spending threshold, and creators would face strict liability.

## 💡 Why it matters

These legislative proposals follow several key security and industry developments:
* **Identity Verification Trends:** The TRACE Act landed less than 24 hours after Microsoft publicly floated user "know your customer" (KYC) requirements for open weights.
* **Debate on Open Models:** John Carmack has publicly argued that open models are not "backyard black hole generators."
* **Cryptographic Risks:** In October, an unreleased Anthropic model discovered a classical, not quantum, attack on elliptic-curve cryptography "without much prodding." Estimated by Anthropic to cost hundreds of millions to billions of dollars, this discovery led the NSA to request that AI labs confine cryptology work to small teams coordinating with the agency.

![figure](https://latent.space/brand/portraits/github.webp)

![figure](https://latent.space/brand/portraits/anthropic.webp)

#AIGovernance #OpenSourceAI #AICongress #TRACEAct

---

*Source: [TRACE Act tracks Open Weights Downloads — Latent Space](https://latent.space/p/ainews-template-substack-style-02ee96225573512b/)*
