---
title: "QuickFetch Threat Actor Uses Supply Chain Attacks to Steal Payment Data"
slug: "quickfetch-threat-actor-uses-supply-chain-attacks-to-steal-payment-data"
description: "Hackers have compromised third-party scripts used by major companies, including DigiCert and Barnes & Noble, to plant malicious code that steals payment card data. The campaign is attributed to a..."
date: 2026-12-24T18:08:30+05:30
tags: [cybersecurity, QuickFetch, supplychain, dataBreach, paymentSecurity]
categories: ["AI", "Cybersecurity", "Threat Intelligence", "Supply Chain Security", "E-commerce Security"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/15/credit-cards.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# QuickFetch Threat Actor Uses Supply Chain Attacks to Steal Payment Data

Hackers have compromised third-party scripts used by major companies, including DigiCert and Barnes & Noble, to plant malicious code that steals payment card data. The campaign is attributed to a threat actor tracked as QuickFetch, which has been active since at least June and has targeted various retailers and service providers.

## 🧩 How it works

The threat actor is suspected of compromising legitimate JavaScript files hosted on cloud platforms such as Amazon S3, Microsoft Azure, and Google Cloud. This is achieved by leveraging stolen or compromised credentials or security misconfigurations in these environments. 

When a customer visits a compromised shopping cart, their browser loads a modified configuration file to retrieve the poisoned JavaScript. This script executes a payment card skimmer that captures sensitive data, including credit card numbers, expiration dates, CVVs, names, addresses, phone numbers, and email addresses. The skimmer encrypts the stolen data using an RSA public key and transmits it to the attackers via WebRTC.

## ⚙️ Key details

- **Attribution**: Sansec linked the activity through a recurring RSA encryption key, shared command-and-control infrastructure, and batches of domains registered seconds apart.
- **Evolution**: Historical data shows QuickFetch began by compromising 72 small online stores, shifted to supply chain attacks in October, and started targeting major businesses in December.
- **Specific Incidents**:
  - **December 21**: Attacker compromised two scripts hosted by privacy software provider Clarip, affecting Barnes & Noble, SparkNotes, Paper Source, Music & Arts, and Musician's Friend. Both scripts were reported and cleaned up the same day.
  - **December 22**: Sansec discovered a payment card skimmer on DigiCert's shopping cart, injected through TransPerfect’s OneLink translation service.
- **Targeting**: Researchers found no malicious code in the configuration files of 77 other OneLink customers, suggesting DigiCert was specifically targeted.

## 📊 Confirmed and Potential Targets

| Target Status | Brands and Organizations |
| :--- | :--- |
| **Confirmed Compromise** | DigiCert, Barnes & Noble, SparkNotes, Paper Source, Music & Arts, Musician's Friend |
| **Past Targets** | Fandango, Gap, Lowe's, Spectrum, PacSun, Uworld, Penn Station, UserWay, SeatEngine, Boletia, The Children's Place |
| **Preparations Found** | StubHub, Samsonite, American Tourister, Brooks Running, Jersey Mike's |

Aside from Fandango, which alerted customers to the incident in mid-November, the presence of a card skimmer and its success in stealing data at the other listed brands remain unverified.

## 💡 Why it matters

The scale of the attack highlights the risks associated with third-party scripts and supply chain dependencies. Sansec has shared a list of indicators of compromise to help defenders detect the servers and domains used in attacks attributed to QuickFetch. To protect their funds, consumers are advised to use one-time virtual cards when shopping online or by setting a spending limit.

![figure](https://www.bleepstatic.com/images/news/u/1220909/2026/December/quickfetch-timeline.jpg)

#cybersecurity #QuickFetch #supplychain #dataBreach #paymentSecurity

---

*Source: [DigiCert, Barnes & Noble sites compromised to steal credit cards](https://www.bleepingcomputer.com/news/security/digicert-barnes-and-noble-sites-compromised-to-steal-credit-cards/)*
