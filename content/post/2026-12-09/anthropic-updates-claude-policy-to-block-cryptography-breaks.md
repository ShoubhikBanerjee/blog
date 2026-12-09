---
title: "Anthropic Updates Claude Policy to Block Cryptography Breaks"
slug: "anthropic-updates-claude-policy-to-block-cryptography-breaks"
description: "Anthropic has updated its usage policy to block its Claude models from researching ways to break widely used cryptography. The changes come after the company and OpenAI discovered mathematical..."
date: 2026-12-09T12:07:43+05:30
tags: [Anthropic, Cryptography, AI, Cybersecurity, PostQuantum]
categories: ["AI", "Artificial Intelligence", "Cybersecurity", "Cryptography", "Technology Policy"]
image: "https://platform.theverge.com/wp-content/uploads/sites/2/2026/01/STK269_ANTHROPIC_2_D.jpg?quality=90&strip=all&crop=0%2C10.732984293194%2C100%2C78.534031413613&w=1200"
author: "Shoubhik Banerjee"
draft: false
---

# Anthropic Updates Claude Policy to Block Cryptography Breaks

Anthropic has updated its usage policy to block its Claude models from researching ways to break widely used cryptography. The changes come after the company and OpenAI discovered mathematical weaknesses in cryptographic systems during internal testing.

## 🔍 Overview
- Anthropic is preventing Claude from developing new or improved attacks against cryptography.
- Safeguards also stop users from solving underlying math problems that secure encryption.

## 🧩 How it works
- Safeguards are applied across Claude Opus 5.5, Fable 5.2, and Mythos 5.2.
- They block research into attacks on standard algorithms, post‑quantum replacements, or secure communication protocols.

## ⚙️ Key details
| Model Variant | Restriction Scope |
|---------------|-------------------|
| Claude Opus 5.5 | Prevent new or improved cryptography attacks |
| Fable 5.2 | Same restriction |
| Mythos 5.2 | Same restriction |
- Safeguards do not prevent adding encryption to apps, fixing insecure configurations, or developing non‑cryptographic quantum algorithms.
- The policy may block some non‑violative work like design of new cryptography or math research.
- Estimated impact: fewer than 0.006% of Claude Opus sessions.

## 🚀 Availability
- Restrictions are already active across the mentioned models and apply to all customers, including security researchers in Anthropic’s Cyber Verification Program.

## 💡 Why it matters
- Recent discoveries by Anthropic (October) and OpenAI (November) revealed weaknesses in elliptic curve cryptography (ECC), a core technology for web security, messaging, banking, and crypto.
- The NSA warned of a "Harvest Now, Decrypt Later" threat and urged a faster transition to post‑quantum standards.
- Google announced Chrome will stop trusting ECDSA P‑256 keys starting March 15, 2027.
- Anthropic says the weaknesses do not affect NIST post‑quantum standards and that the new safeguards reduce risk without blocking legitimate encryption work.

![figure](https://platform.theverge.com/wp-content/uploads/sites/2/2026/01/STK269_ANTHROPIC_2_D.jpg?quality=90&strip=all&crop=0%2C0%2C100%2C100&w=2400)

#Anthropic #Cryptography #AI #Cybersecurity #PostQuantum

---

*Source: [Anthropic blocks Claude from cybersecurity research that could crack encryption](https://www.theverge.com/ai-artificial-intelligence/1052360/anthropic-claude-cryptography-encryption-research)*
*Source: [Anthropic blocks AI-assisted cryptanalysis amid fears of ECC weakness](https://www.bleepingcomputer.com/news/security/anthropic-blocks-ai-assisted-cryptanalysis-amid-fears-of-ecc-weakness/)*
