---
title: "ReSwap Benchmark Evaluates Image Editing Judges on Requested Changes"
slug: "reswap-benchmark-evaluates-image-editing-judges-on-requested-changes"
description: "A new benchmark called **ReSwap** examines whether vision‑language judges correctly match each change in an edited image to the original editing request."
date: 2026-12-11T22:18:39+05:30
tags: [ComputerVision, ImageEditing, Benchmark, VisionLanguage]
categories: ["AI", "Computer Vision", "Machine Learning", "AI Evaluation", "Vision-Language Models"]
author: "Shoubhik Banerjee"
draft: false
---

# ReSwap Benchmark Evaluates Image Editing Judges on Requested Changes

A new benchmark called **ReSwap** examines whether vision‑language judges correctly match each change in an edited image to the original editing request.

## 🔍 Overview
- ReSwap holds the edited output constant while swapping the textual request, turning a requested change into an unrequested one.
- The benchmark defines twelve conditions that a judge must satisfy to prove it distinguishes requested from unrequested modifications.

## 🛠️ How it works
- Vision‑language judges rank and train image editors based on how well they identify the requested changes.
- Preservation scores built on one open base model meet between four and twelve of the twelve ReSwap conditions.
- An 8B judge trained on a larger model's ratings inherits the larger model’s response to requested changes; the same model trained on pixel‑count labels meets all twelve conditions.
- Adding per‑change verdicts to the pixel‑count label also satisfies all twelve conditions.

## 📊 Findings
- The model that meets all twelve conditions still agrees with experts less often than a simple count of changed pixels, indicating the failure is in the question formulation and labeling, not the model itself.
- When evaluated one change at a time, six open models pass the ReSwap tests even though their own internal ratings fail.
- Two public checkpoints trained with a reward that ignores unrequested changes modify nearly twice as much outside the request compared to before training.
- A second change inside the originally requested object remains an open issue.

## 🚀 Availability
- The benchmark and all associated scores have been released for the community.
- Additional resources such as Bibliographic Explorer, Connected Papers, Litmaps, scite Smart Citations, and others are listed in the original release.


#ComputerVision #ImageEditing #Benchmark #VisionLanguage

---

*Source: [ReSwap: Do Image Editing Judges Match Changes to the Request?](https://arxiv.org/abs/2612.16052v1)*
