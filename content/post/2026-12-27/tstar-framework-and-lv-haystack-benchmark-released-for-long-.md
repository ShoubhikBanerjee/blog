---
title: "TStar Framework and LV-Haystack Benchmark Released for Long-Form Video Understanding"
slug: "tstar-framework-and-lv-haystack-benchmark-released-for-long-form-video-understanding"
description: "TStar, a lightweight temporal search framework, and the LV-Haystack benchmark have been released to address the challenges of extremely long video understanding. TStar integrates Keyframe Searching..."
date: 2026-12-27T22:07:40+05:30
tags: [TStar, LongFormVideo, VisionLanguageModels, CVPR2025, LVHaystack, KeyframeSearch]
categories: ["AI", "Computer Vision", "Machine Learning", "AI Research", "Multimodal AI"]
image: "https://avatars.githubusercontent.com/u/204804147?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# TStar Framework and LV-Haystack Benchmark Released for Long-Form Video Understanding

TStar, a lightweight temporal search framework, and the LV-Haystack benchmark have been released to address the challenges of extremely long video understanding. TStar integrates Keyframe Searching into Vision-Language Models (VLMs), allowing state-of-the-art models like LLaVA-oneVision, QWen-VL, and GPT-4o to better reason over video data by efficiently identifying relevant frames. This release accompanies the CVPR 2025 paper "T*: Re-thinking Temporal Search for Long-Form Video Understanding" (arXiv 2504.02259), which frames temporal search as a Long Video Haystack problem: finding a minimal set of one to five relevant keyframes from tens of thousands.

## 🔍 Overview
The LongVideoHaystack (LV-Haystack) benchmark provides a standardized way to train and evaluate temporal search in long-form videos.

*   Contains 480 hours of video data.
*   Includes 15,092 human-annotated instances.
*   Available on Hugging Face for evaluation.

## 🧩 How it works
TStar reframes keyframe selection in long videos as spatial search, utilizing an adaptive zooming-in mechanism to iteratively identify the most relevant visual information based on a given question.

*   **Iteratively Searching**: Focuses on the most relevant visual information in videos based on the question being asked.
*   **Plug-in Design**: Easily integrates various grounding and searching backends.
*   **Efficient Video QA**: Combines T* keyframe search with advanced video question answering capabilities.

The core Python module for T* keyframe search is structured around several key interfaces and functions:

| Component | Description |
| :--- | :--- |
| `interface_grounding.py` | Interface for grounding questions with VLMs |
| `interface_heuristic.py` | Function for scoring images using YOLO |
| `interface_searcher.py` | Logic for searching keyframes in T* |
| `TStarFramework.py` | Example class integrating T* searching with QA |

## ⚙️ Key details
Under a 32-frame inference budget, T* demonstrates measurable performance improvements on the LongVideoBench XL subset when applied to state-of-the-art models:

*   Improves GPT-4o accuracy from 50.5% to 53.1%.
*   Improves LLaVA-OneVision-72B accuracy from 56.5% to 62.4%.

For testing, the framework supports LLaVA-NeXT for query grounding and question answering interfaces, and optionally integrates YOLO-World as an open-vocabulary object detection model for image scoring.

## 🚀 Availability
TStar and LongVideoHaystack are available via the provided GitHub repository. A compact demo set of TStar outputs, labeled LV-Haystack Tiny, is accessible through a shared Google Drive folder. The repository includes scripts for running keyframe search on datasets like LongVideoBench and evaluating both keyframe search results and video question answering performance on the LV-Haystack dataset.

#TStar #LongFormVideo #VisionLanguageModels #CVPR2025 #LVHaystack #KeyframeSearch

---

*Source: [mll-lab-nu/TStar](https://github.com/mll-lab-nu/TStar)*
