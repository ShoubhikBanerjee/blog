---
title: "GPT-6.3 Astra Recovers Shredded Documents in 20 Minutes"
slug: "gpt-6-3-astra-recovers-shredded-documents-in-20-minutes"
description: "Fifteen years after DARPA's Shredder Challenge, Thijs Simonian demonstrated that GPT-6.3 Astra can reconstruct cross-cut documents from a single overhead scan in 20 minutes, without knowing the..."
date: 2026-12-16T18:08:19+05:30
tags: [GPT63Astra, ComputerVision, DocumentReconstruction, DARPA, ShredderChallenge]
categories: ["AI", "Computer Vision", "Multimodal AI", "Document Processing"]
image: "https://latent.space/og/card/post/ainews-template-substack-style-bd107cc9b44bc123/5bad35fa05860a34526bfdc067eef2c8d4c512513bba81283835bc69c04a77bc.png"
author: "Shoubhik Banerjee"
draft: false
---

# GPT-6.3 Astra Recovers Shredded Documents in 20 Minutes

Fifteen years after DARPA's Shredder Challenge, Thijs Simonian demonstrated that GPT-6.3 Astra can reconstruct cross-cut documents from a single overhead scan in 20 minutes, without knowing the original content or page count.

## 🔍 Overview
In October 2011, DARPA offered $50,000 to anyone who could answer questions about five shredded handwritten documents. Nearly 9,000 teams signed up for the Shredder Challenge, receiving scans of over 10,000 pieces. It took 33 days for one team to solve all five puzzles. The winning team, All Your Shreds Are Belong to U.S., used software to propose matches that humans verified. Writing the code and assembling the pieces required nearly 600 person-hours.

## 🧩 How it works
Thijs Simonian fed a W-9, a sample Social Security card, an invoice, and a photo of his dog Albert through a P-4 cross-cut shredder. He then fed the resulting fragments to GPT-6.3 Astra. The model put all four documents back together from an overhead scan in 20 minutes. Unlike the 2011 challenge, Astra did not know what had been shredded or how many pages to look for.

## 💡 Why it matters
This development highlights the shift in computer vision and document reconstruction capabilities. While the 2011 Shredder Challenge relied on human-assisted computer vision to reconstruct more than 10,000 fragments, modern models handle this task autonomously. Related work in the field includes:
*   Freeman & Garder Computer solves uniformly gray jigsaws using geometry alone.
*   MIT's probabilistic jigsaw solver reconstructs images from shuffled square patches using visual compatibility and probabilistic inference.
*   Researchers demonstrated reconstruction of a 22,834-piece image puzzle.
*   Noroozi & Favaro used jigsaw solving to teach neural networks visual representations without human labels.
*   Self-supervised deep reconstruction achieved over 90% adjacency accuracy on 100 mixed strip-shredded documents containing 2,292 fragments.
*   ShredBench (ACL 2026) evaluates multimodal LLMs on 756 documents, noting substantial degradation as fragmentation increases.
*   Instagram's Unshredder challenge turns image reconstruction into an engineering recruitment puzzle.

![figure](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/210a4121-8771-46b5-8928-e793b6445ef7/the-art-of-unshredding.png?t=1797397715)

#GPT-6.3Astra #ComputerVision #DocumentReconstruction #DARPA #ShredderChallenge

---

*Source: [GPT-6.3 Unshreds Paper and Shreds Minds — Latent Space](https://latent.space/p/ainews-template-substack-style-bd107cc9b44bc123/)*
