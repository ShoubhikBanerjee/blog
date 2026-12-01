---
title: "Surya 689M released as open-source document OCR model"
slug: "surya-689m-released-as-open-source-document-ocr-model"
description: "Surya, a 689M parameter document OCR and layout Vision-Language Model (VLM), has been released under the Apache 2.0 license. The model focuses on high accuracy and speed for document parsing tasks..."
date: 2026-12-01T12:07:23+05:30
tags: [Surya, OCR, VisionLanguageModel, Apache2, DocumentAI]
categories: ["AI", "Computer Vision", "Open Source", "Document Processing", "Machine Learning"]
image: "https://avatars.githubusercontent.com/u/176631703?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Surya 689M released as open-source document OCR model

Surya, a 689M parameter document OCR and layout Vision-Language Model (VLM), has been released under the Apache 2.0 license. The model focuses on high accuracy and speed for document parsing tasks while maintaining lightweight local dependencies.

## 🔍 Overview
Surya is named after the Hindu sun god, who has universal vision. It is designed for document OCR and layout analysis, serving as a key component in a managed platform that also uses other models like Chandra.

## 🧩 How it works
The model operates with zero heavy local ML dependencies. The `surya-ocr` package acts as a lightweight client or orchestrator that communicates with:
*   `vllm` (via Docker or Podman)
*   `llama-server` (llama.cpp)
*   `mlx_vlm.server` (Apple Silicon)

Key capabilities include:
*   Layout analysis for elements such as `Table`, `Picture`, `SectionHeader`, `Equation`, and `Form`
*   Reading order and token-count estimates
*   Table extraction as HTML (`<table>`, `<tr>`, `<th>`, `<td>`) with merged cells handled via `colspan` / `rowspan`
*   Multilingual support, scoring 74.9% on an internal benchmark set of 91 languages

## ⚙️ Key details
Performance metrics for Surya indicate strong benchmark results and improved throughput:
*   **Accuracy**: Scores 85.9 on OmniParseBench (highest among open models under 1B parameters scored by the developers) and 83.7% on olmOCR-bench.
*   **Speed**: Achieves a throughput of 4.5 pages/s on one H100 at 192 DPI, which is 1.7x faster than Surya 2 with MTP.
*   **Source Materials**: Example pages are drawn from OmniParseBench, olmOCR-bench (Ai2, ODC-BY 1.0), US federal forms (public domain), the Library of Congress (Carrie Chapman Catt Papers, public domain), ParseBench (Apache 2.0), and a Japanese form derived from the National Tax Agency (Public Data License 1.0).

## 🚀 Availability
The Surya code is licensed under Apache 2.0. A Datalab API turns documents into verifiable knowledge that agents can act upon, allowing users to parse, extract, fill, and edit documents. Every result is traceable back to its specific page and position. New users can start with about 5,000 free convert pages every month using a work email, and a free public playground is available for immediate use.

#Surya #OCR #VisionLanguageModel #Apache2 #DocumentAI

---

*Source: [datalab-to/surya](https://github.com/datalab-to/surya)*
