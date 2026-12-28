---
title: "SUPIR Model Released for Practical Photo-Realistic Image Restoration"
slug: "supir-model-released-for-practical-photo-realistic-image-restoration"
description: "SUPIR has been released as a new development for photo-realistic image restoration. The project, titled 'Scaling Up to Excellence: Practicing Model Scaling for Photo-Realistic Image Restoration In..."
date: 2026-12-28T22:12:55+05:30
tags: [SUPIR, ImageRestoration, ComputerVision, AIModels, DeepLearning]
categories: ["AI", "Machine Learning", "Computer Vision", "AI Research", "Image Processing"]
image: "https://avatars.githubusercontent.com/u/73241052?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# SUPIR Model Released for Practical Photo-Realistic Image Restoration

SUPIR has been released as a new development for photo-realistic image restoration. The project, titled "Scaling Up to Excellence: Practicing Model Scaling for Photo-Realistic Image Restoration In the Wild," aims to provide practical algorithms for restoring images in real-world conditions. An accompanying paper and project page have been made available, along with an online demo and code repository.

## 🧩 How it works
SUPIR relies on several dependent models to function, including SDXL CLIP encoders and LLaVA components. The system offers two main model variants:
* **SUPIR-v0Q**: Designed for high generalization and high image quality in most cases, using default training settings from the paper.
* **SUPIR-v0F**: An alternative variant available for download.

For photo-realistic enhancement, users can optionally utilize replacement models like Juggernaut-XL_v9_RunDiffusionPhoto_v2, which substitutes the standard SDXL base model. A distilling model is also available for specific configurations.

## ⚙️ Key details
The project involves researchers from Shenzhen Institute of Advanced Technology, Shanghai AI Laboratory, University of Sydney, The Hong Kong Polytechnic University, ARC Lab Tencent PCG, and The Chinese University of Hong Kong. The authors include Fanghua Yu, Jinjin Gu, Zheyuan Li, Jinfan Hu, Xiangtao Kong, Xintao Wang, Jingwen He, Yu Qiao, and Chao Dong. 

Installation for local use requires setting up a Python 3.8 environment via Conda. Users who can connect to Hugging Face are advised to set specific CLIP paths to None in the configuration file, as the required CLIP models will be downloaded automatically. Model weights for SUPIR-v0Q and SUPIR-v0F are provided via Baidu Netdisk and Google Drive.

## 🚀 Availability
Users can interact with SUPIR through multiple channels:
* **Online Demo**: Available at suppixel.ai (supir.suppixel.ai), allowing users to upload photos and choose output sizes directly in a browser.
* **Account Requirement**: Processing on the online platform requires a SupPixel account and credits, though no local GPU or installation is needed.
* **Code Repository**: The code can be cloned from GitHub at Fanghua-Yu/SUPIR.

#SUPIR #ImageRestoration #ComputerVision #AIModels #DeepLearning

---

*Source: [Fanghua-Yu/SUPIR](https://github.com/Fanghua-Yu/SUPIR)*
