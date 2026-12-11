---
title: "Cryptomus rebrands to Enigmoss with botnet-like infrastructure after UK sanctions"
slug: "cryptomus-rebrands-to-enigmoss-with-botnet-like-infrastructure-after-uk-sanctions"
description: "Cryptomus, a cryptocurrency exchange sanctioned by the United Kingdom in October for processing transactions benefiting Russian banks, is undergoing its fifth reincarnation by adopting a new brand..."
date: 2026-12-11T22:18:39+05:30
tags: [Cryptomus, Enigmoss, Heleket, CryptoSanctions, AML, Cybercrime]
categories: ["AI", "Cybersecurity", "Cryptocurrency", "Financial Regulation", "Cybercrime"]
author: "Shoubhik Banerjee"
draft: false
---

# Cryptomus rebrands to Enigmoss with botnet-like infrastructure after UK sanctions

Cryptomus, a cryptocurrency exchange sanctioned by the United Kingdom in October for processing transactions benefiting Russian banks, is undergoing its fifth reincarnation by adopting a new brand name, "Enigmoss," and a resilient infrastructure designed to bypass domain seizures.

## 🔍 Background
Cryptomus, previously known as Xeltox Enterprises, Certa Payments, and most recently Heleket, has been at the center of multiple regulatory actions:
*   **Canada (2024/2025):** Canadian regulators fined the platform CAD $176 million for anti-money laundering (AML) violations, noting it failed to report thousands of transactions linked to sanctions evasion, fraud, ransomware, and child exploitation. Xeltox has appealed this fine, arguing it is merely a licensee of the platform from a Panama-based company, Padel West S.A.
*   **U.K. (October 8):** The U.K. issued sanctions freezing Cryptomus assets at U.K. banks and barring British companies from doing business with it. The sanctions cited the exchange's role in processing payments benefiting the Russian government and its financial institutions.
*   **Transaction Volume:** In April 2026, TRM Labs reported that Cryptomus had processed over $7 billion in transactions since its 2022 inception, a volume that declined after the platform instituted "know your customer" (KYC) rules.

## 🧩 Infrastructure and Branding
Following the U.K. sanctions, the entity operating as Heleket transitioned to the "Enigmoss" brand. This transition involved registering dozens of new payment-related domains in rapid bursts through Global Domain Group LLC. These domains, including `enigmoss[.]com`, `rootpeek[.]com`, and `cryptomire[.]com`, largely point to the same IP address (70.34.245,42) registered to a Florida internet provider but mapping to a server in Poland.

The new Enigmoss SDKs, published on GitHub, Packagist, npm, and PyPI, include a fallback mechanism. If a payment API or domain is seized, the SDKs automatically query `tavrion[.]org` within seconds to retrieve a signed replacement payment API domain and swap the customer-facing checkout brand.

| Domain | Status/Notes |
| :--- | :--- |
| `heleket[.]com` | Placed on client hold status by registrar Namecheap on November 13 |
| `heleket[.]hk` | Registered at Eranet International Ltd. the day after the .com hold |
| `tavrion[.]org` | Fallback domain for Enigmoss SDKs; parked at Russian reseller HQClouds |
| `tavrion[.]net` | Registered in March 2026 by Art and Impact Ltd., a dissolved U.K. entity |

## 💡 Operational Shifts
Merchants previously relying on Heleket have shifted to Enigmoss. For instance, the disposable SMS service MistSMS and mobile number service eSIMgrove now reference Enigmoss for payment processing, even though their digital footprints still contain meta tags or DNS records for Heleket. Certificate transparency logs for domains like `rootpeek[.]com` and `cryptomire[.]com` show live API documentation portals that are verbatim copies of Heleket's, set to Moscow Time (UTC+3).

In late November, Heleket halted withdrawals, citing a "technical issue" amid reports of unauthorized attempted withdrawals, coinciding with the suspension of its primary domain and the rapid deployment of the new Enigmoss infrastructure.

![figure](https://krebsonsecurity.com/wp-content/uploads/2026/12/enigmoss-python-sdk-tavrion.png)

![figure](https://krebsonsecurity.com/wp-content/uploads/2026/12/cryptomus-heleket-appeal.png)

#Cryptomus #Enigmoss #Heleket #CryptoSanctions #AML #Cybercrime

---

*Source: [Sanctioned Exchange Cryptomus Rebrands, Embraces Botnet Model](https://krebsonsecurity.com/2026/12/sanctioned-exchange-cryptomus-rebrands-embraces-botnet-model/)*
