---
title: "AI Pipeline Segments Larynx Movements in Real-Time MRI for Speech Analysis"
slug: "ai-pipeline-segments-larynx-movements-in-real-time-mri-for-speech-analysis"
description: "A new study introduces a larynx segmentation and analysis pipeline for mid-sagittal speech production real-time MRI. Utilizing Mask2Former, the pipeline combines supervised learning with..."
date: 2026-12-10T18:17:30+05:30
tags: [ComputerVision, SpeechProduction, MedicalImaging, Mask2Former]
categories: ["AI", "Computer Vision", "Healthcare AI", "Machine Learning"]
author: "Shoubhik Banerjee"
draft: false
---

# AI Pipeline Segments Larynx Movements in Real-Time MRI for Speech Analysis

A new study introduces a larynx segmentation and analysis pipeline for mid-sagittal speech production real-time MRI. Utilizing Mask2Former, the pipeline combines supervised learning with semi-supervised refinement to analyze the spatiotemporal dynamics and coordination of laryngeal movements.

## 🧩 How it works
The pipeline operates based on the following training and architecture details:
- **Model architecture**: The system utilizes Mask2Former for larynx segmentation in mid-sagittal speech production real-time MRI.
- **Learning approach**: It combines supervised learning with semi-supervised refinement. While semi-supervised learning achieves modest improvements, it can sometimes degrade performance and cannot reach the fully supervised upper bound.
- **Annotation efficiency**: Sufficient segmentation performance is achieved with 33 to 79 annotations per participant (representing 25% to 60% of 794 training samples across 6 participants) using a 5% marginal gain threshold. Additional annotations beyond this yield diminishing returns.

## 💡 Why it matters
This development enables deeper research into how speech is produced:
- **Capturing dynamics**: Results from a sample phonetic study on Mandarin tones demonstrate the capability of mid-sagittal speech production real-time MRI to capture spatiotemporal laryngeal dynamics, including both intrinsic and extrinsic pitch control and laryngeal constriction mechanisms.
- **Linguistic research**: The proposed pipeline opens new avenues for studying laryngeal behaviors in linguistic contrasts such as voicing, tone, and phonation types using real-time MRI.

#ComputerVision #SpeechProduction #MedicalImaging #Mask2Former

---

*Source: [Larynx segmentation in mid-sagittal speech production real-time MRI](https://arxiv.org/abs/2612.14291v1)*
