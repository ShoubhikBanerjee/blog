---
title: "IBM Releases Granite Docling V2 for Structured Document Conversion"
slug: "ibm-releases-granite-docling-v2-for-structured-document-conversion"
description: "The Docling team at IBM is releasing Granite Docling V2: two compact, open models that turn any page into a complete, structured document in a single step, with every element in its place."
date: 2026-11-30T22:10:31+05:30
tags: [Granite, Docling, DocumentAI, OpenSource, IBM]
categories: ["AI", "Machine Learning", "Document Processing", "Natural Language Processing", "Open Source"]
image: "https://cdn-uploads.huggingface.co/production/uploads/63c64fdd77caf00391006211/w26nJ_bJx4XwNsIpoSSLJ.png"
author: "Shoubhik Banerjee"
draft: false
---

# IBM Releases Granite Docling V2 for Structured Document Conversion

The Docling team at IBM is releasing Granite Docling V2: two compact, open models that turn any page into a complete, structured document in a single step, with every element in its place.

## 📁 Document Understanding

Granite Docling V2 builds on SmolDocling and Granite Docling 258M, keeping the useful trait of a small model that reads the whole page while improving accuracy significantly.

- The new 500M model is faster than Granite Docling 258M
- Granite Docling V2 2B provides the highest accuracy across ten benchmarks and the best page layout
- Models read dense pages, small print, complex tables and formulas, handling scientific papers, financial reports, forms, newspapers and slides

## ⚙️ Model Variants

| Model | Accuracy | Speed |
|-------|----------|-------|
| 2B | Most accurate across ten benchmarks | Standard |
| 500M | Close behind 2B in accuracy | 18.49 pages per second on a single GPU |

Both models process pages efficiently, with the 500M model focusing more closely on dense pages and small print to stay fast on simpler content.

## 🌐 Open Standards and Integration

The models output in DocLang, an open format developed by a working group founded by IBM, NVIDIA, Red Hat, ABBYY and HumanSignal under LF AI & Data. Every element — headings, paragraphs, tables, formulas and pictures — retains its type, page position and reading order.

- Output converts to Markdown, HTML or JSON for search, RAG and agents
- Can extract specific elements like tables, formulas or text
- Open under Apache 2.0 license
- Compatible with Hugging Face Transformers, vLLM, MLX-VLM on Apple silicon, and Docling

## 💡 Performance and Availability

Granite Docling V2 sets a new accuracy-speed frontier across ten document conversion benchmarks. Flash variants deliver the same accuracy with even faster performance in IBM watsonx platforms.

Try the models in the Granite Docling V2 Playground, compare results in the Docling Benchmark Explorer, or read the technical report at docling.ai.

#Granite #Docling #DocumentAI #OpenSource #IBM

---

*Source: [Granite Docling V2: Compact Vision-Language Models for End-to-End Document Conversion](https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models)*
