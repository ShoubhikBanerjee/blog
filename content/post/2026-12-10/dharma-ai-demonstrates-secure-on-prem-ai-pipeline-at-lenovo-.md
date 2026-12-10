---
title: "Dharma‑AI Demonstrates Secure On‑Prem AI Pipeline at Lenovo‑NVIDIA Hackathon"
slug: "dharmaai-demonstrates-secure-onprem-ai-pipeline-at-lenovonvidia-hackathon"
description: "Dharma‑AI spent a weekend at Lenovo's factory for a joint Lenovo‑NVIDIA hackathon and built a full‑stack, on‑premise AI pipeline that keeps all data inside a single ThinkStation PGX."
date: 2026-12-10T22:09:02+05:30
tags: [Lenovo, NVIDIA, AI, Security, Privacy]
categories: ["AI", "Artificial Intelligence", "Enterprise Computing", "Data Privacy", "Machine Learning"]
image: "https://cdn-uploads.huggingface.co/production/uploads/6a725daa5ca641a21ab61956/xwsPBv6EmWbRSZIAiZMyB.png"
author: "Shoubhik Banerjee"
draft: false
---

# Dharma‑AI Demonstrates Secure On‑Prem AI Pipeline at Lenovo‑NVIDIA Hackathon

Dharma‑AI spent a weekend at Lenovo's factory for a joint Lenovo‑NVIDIA hackathon and built a full‑stack, on‑premise AI pipeline that keeps all data inside a single ThinkStation PGX.

## 🔧 Hackathon Overview
- Dharma‑AI was one of the startups selected by Lenovo and NVIDIA for their hackathon.
- On November 28‑29, five Dharma team members attended the event at Lenovo's factory.
- The brief was to build on the ThinkStation PGX, Lenovo's desktop powered by the NVIDIA GB10 Grace Blackwell chip with 128 GB unified memory, and push the hardware to its limits.

## 🛠️ Technical Implementation
- On the PGX we **trained two models**, **quantized two**, **served four models concurrently**, and let **two models keep learning overnight**.
- Requests arrive from Claude (where the employee already works) with an instruction and an attachment (PDF, photo, Word, CSV or Excel).
- A FastAPI gateway on the PGX accepts Anthropic Messages format and forwards the request to the processing pipeline.

### Decision Pipeline
1. **First decision – sensitivity classification** (page‑by‑page):
   - *Not sensitive*, *anonymizable*, or *not anonymizable*.
   - If any page is not anonymizable, the whole request stays local.
2. **Second decision – complexity rating**: *easy*, *medium* or *complex*.
   - **Auto mode routing**:
     - Easy → **Nemotron** on the PGX (local).
     - Medium → **Claude Sonnet** (external).
     - Complex → **Claude Opus** (external).
3. **Anonymizable content** passes through an anonymizer that replaces sensitive values with placeholders.
4. The model generates an answer; the PGX swaps placeholders back with the real values from a vault that never leaves the machine.
5. Every decision is logged for audit and future training.

### Security Guarantees
- Every request is classified into three confidentiality levels, page by page.
- If the anonymizer or placeholder vault is down, **nothing leaves** the machine.
- If the local model is down, the user receives an error—there is **no silent fallback** to the cloud.
- External models only ever see placeholders.
- All components run on a single ThinkStation PGX inside the company.

## 📊 Compliance Context
- Gartner survey of 302 cybersecurity leaders (Mar‑May 2025): **69 %** of organizations suspected or had evidence that employees use public GenAI tools the company prohibits.
- Gartner predicts that by 2030 more than **40 %** of enterprises will face security or compliance incidents caused by that unauthorized use.

## 📄 Example Data Handling
- A demo board‑meeting minutes document (acquisition ceiling R$195 M, 12.4 % price adjustment, 140 positions cut) contains **zero personal‑data entities**; a perfect PII filter would let it through untouched.
- Sensitive items that need special rules include database passwords, API keys, AWS keys and JWT tokens.
- Validating a CPF (Brazilian taxpayer number) requires the real CPF; a PIX receipt is sensitive because it carries names, CPFs and account numbers; a tender bid is sensitive because of its numbers.

## 🚀 Availability
- The entire solution runs on a single ThinkStation PGX inside the enterprise, ensuring that **no raw data ever leaves the premises**.


![figure](https://cdn-uploads.huggingface.co/production/uploads/6a725daa5ca641a21ab61956/t48ZNgRw5UD_vViDRDs9T.png)

![figure](https://cdn-uploads.huggingface.co/production/uploads/6a725daa5ca641a21ab61956/xMTvHkbYNhELZ1bxv-TsX.png)

![figure](https://cdn-uploads.huggingface.co/production/uploads/6a725daa5ca641a21ab61956/LxU6FIBqWSLFmsVIJhBg_.gif)

#Lenovo #NVIDIA #AI #Security #Privacy

---

*Source: [What You Can Build in 24 Hours with Small Language Models on a Lenovo ThinkStation PGX (NVIDIA GB10)](https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx)*
