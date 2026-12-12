---
title: "ShinyHunters Affiliate Scans 1.8M Apps for Secrets Amid Rising Bank Trojans"
slug: "shinyhunters-affiliate-scans-1-8m-apps-for-secrets-amid-rising-bank-trojans"
description: "A suspected ShinyHunters affiliate conducted a distributed operation to download 1.8 million Android application packages from multiple app stores, decompile them, and scan their code for hardcoded..."
date: 2026-12-12T22:07:44+05:30
tags: [ShinyHunters, MobileSecurity, ReverseEngineering, BankingTrojans, AI]
categories: ["AI", "Cybersecurity", "Mobile Threats", "AI Applications"]
image: "https://www.bleepstatic.com/content/posts/2026/12/09/mobile-app-attack.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# ShinyHunters Affiliate Scans 1.8M Apps for Secrets Amid Rising Bank Trojans

A suspected ShinyHunters affiliate conducted a distributed operation to download 1.8 million Android application packages from multiple app stores, decompile them, and scan their code for hardcoded secrets. The findings, which included credentials and tokens, were automatically routed to a Telegram group and sold to the highest bidder. This large-scale automated reconnaissance highlights the growing threat to financial services, as digital.ai telemetry indicates a steady increase in attacks against such applications.

## 📊 Attack Trends

- The share of monitored apps experiencing at least one attack event rose from 62% in 2023 to 67% in 2024, 87% in 2025, and 91% in 2026.
- In 2026, monitored iOS applications experienced an 86% attack rate, compared with 89% for Android.
- These figures represent the percentage of monitored applications that experienced at least one attack event, such as tampering, repackaging, dynamic instrumentation, or execution in an unsafe environment.
- Financial institutions that have historically allocated more application protection resources to Android may need to reassess those assumptions.

| Year | Attack Rate (Percent of Monitored Apps) |
| :--- | :--- |
| 2023 | 62% |
| 2024 | 67% |
| 2025 | 87% |
| 2026 | 91% |

## 🧩 How It Works

Attackers obtain an application package, decompile it using JADX or IDA Pro, and examine its code and behavior to understand how it works. They may look for hardcoded credentials, API endpoints, authentication mechanisms, transaction logic, and security controls. The 1.8-million-app operation illustrates the scale that AI-fueled automated reconnaissance can reach; when attackers automate portions of the discovery and analysis process, they can examine all of the apps in the App or Play Store rather than picking and choosing.

## ⚙️ Key Details

- A campaign documented by Group-IB illustrates another option: the GoldFactory group reverse-engineered 27 legitimate banking applications and injected malicious code using publicly available frameworks.
- The modified applications retained the appearance and functionality of the originals while incorporating code designed to facilitate fraud.
- Group-IB identified 30 targeted financial organizations, primarily in Indonesia.
- Banking trojans such as RemControl, PromptSpy, and Perseus demonstrate how generative AI is entering the mobile threat landscape.
- These tools can use AI to create convincing fake login interfaces over legitimate banking applications and help take control of victims' devices.

#ShinyHunters #MobileSecurity #ReverseEngineering #BankingTrojans #AI

---

*Source: [Mobile Apps Are on the Front Line of Financial Cybercrime](https://www.bleepingcomputer.com/news/security/mobile-apps-are-on-the-front-line-of-financial-cybercrime/)*
