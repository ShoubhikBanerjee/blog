---
title: "Supply chain attack on SerDia exposes over a thousand enterprise devices"
slug: "supply-chain-attack-on-serdia-exposes-over-a-thousand-enterprise-devices"
description: "In early December, threat actors launched a supply chain attack that pushed a credential stealer onto customer machines via the update channel for SerDia, the engine-diagnostic software made by..."
date: 2026-12-21T22:07:33+05:30
tags: [SupplyChain, CredentialStealer, Cybersecurity, DataBreaches]
categories: ["AI", "Cybersecurity", "Data Breaches", "Threat Intelligence", "Credential Management"]
image: "https://www.bleepstatic.com/content/posts/2026/12/17/specops-please-logon.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Supply chain attack on SerDia exposes over a thousand enterprise devices

In early December, threat actors launched a supply chain attack that pushed a credential stealer onto customer machines via the update channel for SerDia, the engine-diagnostic software made by German manufacturer DEUTZ AG. Microsoft Threat Intelligence’s research says it affected more than a thousand devices across hundreds of enterprises.

## 🧩 How it works
Once the stealer runs, it collects saved passwords, session cookies and tokens, bundles them into a log, and sends it to the attacker's server, often before anything detects it. The scripts were built to collect:
- Saved browser passwords
- Session cookies
- Windows Credential Manager data
- SSH keys
- Cloud credentials
- VPN configurations

Others, like ALIEN TXTBASE, bundle the logs into datasets to distribute on the dark web.

## 💡 Why it matters
Infostealer-sourced credentials are a significant component of modern data exposure. According to Outpost24’s 2026 Credential Exposure Benchmark Report, of 31.5 million exposed credentials analyzed, fewer than 3% were taken directly from infected devices, with the vast majority sourced from breach dumps and combolists. However, infostealer-sourced credentials still turned up at 72% of the organizations in the report and are much more likely to reflect recent theft.

Mandiant found that at least 79.7% of the accounts used in the Snowflake attacks had previously exposed credentials, with the earliest exposure traced back to infections in November 2020. In a separate incident in June 2026, a self-described white hat hacker took over a video director's Restream account and streamed on IGN's Twitch channel; the credentials had been in infostealer dumps since at least April 1. Verizon’s Data Breach Investigation Report found stolen credentials are involved in 44.7% of breaches.

## ⚙️ Key details
| Tool | Function |
|---|---|
| Specops Password Auditor | Free, read-only tool that scans Active Directory for passwords that appear in known breach datasets, and reports expired, identical and blank passwords. |
| Specops Password Policy with Breached Password Protection | Checks Active Directory continuously against more than 6 billion breached passwords, with the list updated daily. Sources include Specops' honeypot network and threat intelligence, including monitoring of infostealer logs. |

#SupplyChain #CredentialStealer #Cybersecurity #DataBreaches

---

*Source: [Why Infostealer-Stolen Passwords Outlive the Infection](https://www.bleepingcomputer.com/news/security/why-infostealer-stolen-passwords-outlive-the-infection/)*
