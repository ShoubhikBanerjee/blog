---
title: "Coinbase Stops $87.5M Corporate Theft via Solana Deposit Bug"
slug: "coinbase-stops-87-5m-corporate-theft-via-solana-deposit-bug"
description: "Coinbase reported that attackers stole $87.5 million in corporate funds on Christmas Day by exploiting a flaw in its Solana deposit processing. No customer funds were affected."
date: 2026-12-30T18:08:12+05:30
tags: [Coinbase, Solana, CryptoSecurity, Blockchain]
categories: ["AI", "Cryptocurrency", "Security", "Finance", "Blockchain Technology"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/21/coinbase.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Coinbase Stops $87.5M Corporate Theft via Solana Deposit Bug

Coinbase reported that attackers stole $87.5 million in corporate funds on Christmas Day by exploiting a flaw in its Solana deposit processing. No customer funds were affected.

## 🔍 Overview
- Attackers stole $87.5 million in corporate funds.
- 54 accounts received hundreds of fake deposits.
- No customer funds were impacted.

## 🧩 How It Worked
- Attackers used a technique tested on Solana since May 2025.
- They closed an empty token account owned by a Coinbase deposit address.
- They reopened the same address under their own wallet and sent tokens within a single transaction.
- Coinbase's software checked the address balance without verifying ownership change, allowing tokens to be credited to the attacker's account.

## ⚙️ Key Details
- Loss: $87.5 million (~1% of $8.6-billion cash and cash equivalents as of September-30-2026).
- 54 accounts were affected.
- 1:1 customer asset holdings were maintained; no unauthorized access to Coinbase systems.

## 🚨 Response
- The incident was flagged within 8 minutes.
- Engineers halted fraudulent credits within 34 minutes.
- $16.2 million in fake deposits were blocked and $11 million was reversed before withdrawal.
- Coinbase deployed a patch and added an automatic safeguard to pause Solana processing if discrepancies occur.
- Technical details were shared with Crypto-ISAC and other exchanges.
- Coinbase is working with law enforcement to trace and recover the stolen funds.

![figure](https://www.bleepstatic.com/images/news/u/1109292/2026/coinbase-attack-flow.jpg)

#Coinbase #Solana #CryptoSecurity #Blockchain

---

*Source: [Coinbase says Christmas Day hack didn't affect customer funds](https://www.bleepingcomputer.com/news/security/coinbase-says-december-crypto-theft-didnt-affect-customers/)*
