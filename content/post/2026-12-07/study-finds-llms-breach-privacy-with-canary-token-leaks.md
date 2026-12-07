---
title: "Study finds LLMs breach privacy with canary token leaks"
slug: "study-finds-llms-breach-privacy-with-canary-token-leaks"
description: "Researchers submitted nearly two million AI prompts containing unique, trackable secrets to AI providers to monitor where those secrets surfaced. The investigation revealed security breaches, prompt..."
date: 2026-12-07T22:12:04+05:30
tags: [LLM, DataPrivacy, AIGovernance, CyberSecurity, CanaryTokens]
categories: ["AI", "Artificial Intelligence", "Data Security", "Privacy", "Infrastructure"]
author: "Shoubhik Banerjee"
draft: false
---

# Study finds LLMs breach privacy with canary token leaks

Researchers submitted nearly two million AI prompts containing unique, trackable secrets to AI providers to monitor where those secrets surfaced. The investigation revealed security breaches, prompt theft, and widespread failures to protect customer data.

## 🔍 Overview

Over a five-month period from July through November 2026, investigators submitted approximately two million prompts containing unique URLs and canary token credentials to widely used AI services. They monitored the outcomes after inference to assess data protection practices. The findings uncovered three significant issues:
*   Evidence of provider compromises.
*   Unauthorized access to customer prompts by inference marketplace providers.
*   Failures in privacy and data-handling practices.

## ⚙️ Key details

The investigation identified specific instances where data protection failed:
*   **Provider Compromises**: Activity indicated that data from at least three AI providers was exposed. Seeded test prompts were used in attempts to access controlled test systems and canary AWS accounts.
*   **Marketplace Access**: Multiple resellers operating through an AI inference marketplace were able to view and retain customer prompts using standard logging capabilities. This access occurred without exploiting a vulnerability or bypassing platform controls.
*   **Privacy Violations**: Providers appeared not to honor customer privacy settings or published policies. Examples included prompts submitted to U.S.-based providers being transmitted to Chinese AI organizations, unique URLs being accessed months after a single inference request, and one seeded link ultimately appearing in an internal company chat in China.

#LLM #DataPrivacy #AIGovernance #CyberSecurity #CanaryTokens

---

*Source: [Privacy Violations in LLMs - Schneier on Security](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html)*
