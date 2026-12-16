---
title: "Google Releases Gemini Decision 2 for Fast, Multimodal Classification"
slug: "google-releases-gemini-decision-2-for-fast-multimodal-classification"
description: "Today, Google released Gemini Decision 2, its latest decision model. This update improves native multimodal and long-context accuracy while running faster than the previous Gemini Decision 1. Since..."
date: 2026-12-16T12:08:26+05:30
tags: [Gemini, AI, Classification, Multimodal, API]
categories: ["AI", "Machine Learning", "AI Models", "Natural Language Processing"]
image: "https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-decision-2__key-artlockup__light.width-1300.png"
author: "Shoubhik Banerjee"
draft: false
---

# Google Releases Gemini Decision 2 for Fast, Multimodal Classification

Today, Google released Gemini Decision 2, its latest decision model. This update improves native multimodal and long-context accuracy while running faster than the previous Gemini Decision 1. Since the Gemini Decisions API launched last month, teams across Google and external developers have processed more than 30 billion decisions through the service.

## ⚙️ Key Details

*   **Performance:** Ties for the top spot on the Artificial Analysis Decision Index with a score of 79.
*   **Latency:** Lowers end-to-end API latency to 120–170 ms.
*   **Context:** Supports up to 256K tokens in a single request.
*   **Input Types:** Handles text, images, audio, video, or PDFs.
*   **Output:** Directly returns probability scores for fixed questions in one step.

## 🧩 How It Works

Unlike generative models that write text word by word, Gemini Decision 2 takes shared inputs (text, images, audio, video, or PDFs) along with fixed questions and directly returns probability scores for each option in a single step. This architecture allows users to ask hundreds of yes/no, multiple-choice, or rubric-scoring questions against one shared input in milliseconds. Key capabilities enabled by this model include:

*   **Multi-step Reasoning:** Runs dozens of compliance and rubric checks over contracts, PDFs, and multi-turn agent histories.
*   **Visual Grounding:** Verifies screen state before clicking and scores video frames directly.
*   **Benchmark Performance:** Achieves higher scores on AA-Omniscience-Decision and MMLU-Pro, enabling fast grading of technical content and routing of complex queries.
*   **Tool-Use Judgment:** Decides when to call a tool, route a query to a faster Gemini model, or escalate to deeper reasoning.
*   **Ranking Accuracy:** Reranks candidate documents or products in search and RAG pipelines within a single request.

## 🏢 Internal and External Applications

Google uses the Decisions API internally for several high-volume tasks:

*   **YouTube:** Evaluates content quality signals at scale for its recommendation system using calibrated probabilities, which are faster and more accurate than generative calls.
*   **Google Shopping:** Uses the API to prefer reliable, competitively priced offers over listings with high shipping fees or higher total prices, turning long instructions with more than 10 quality preferences into a single decision: "Is this offer good for buyers?"

External and operational teams use the model for parallel policy and triage checks across chat threads, emails, smartphone photos, and multi-page PDFs. Reliable confidence scores allow these teams to clear obvious non-matches automatically, reducing manual follow-up reviews. Operations teams score customer calls directly from audio recordings to obtain quality checks, compliance flags, and call routing without a separate speech-to-text system. Engineering teams inspect images and video to grade issue severity and reduce false alarms.

## 🚀 Availability and Pricing

Gemini Decision 2 is available today through the Gemini Decisions API in Google AI Studio and in public preview in Gemini for business. 

*   **Cost:** $0.10 per 1M input tokens and $0 for output tokens.
*   **Billing Structure:** Shared input is billed once per request regardless of the number of questions evaluated. There are no output-token charges or variable thinking-token bills.
*   **Free Tier:** A no-cost tier is available in Google AI Studio for prototyping.

#Gemini #AI #Classification #Multimodal #API

---

*Source: [Gemini Decision 2: A frontier decision model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)*
