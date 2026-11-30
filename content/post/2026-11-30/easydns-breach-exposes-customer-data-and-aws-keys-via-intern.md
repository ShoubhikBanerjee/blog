---
title: "easyDNS Breach Exposes Customer Data and AWS Keys via Internal System Access"
slug: "easydns-breach-exposes-customer-data-and-aws-keys-via-internal-system-access"
description: "Canadian domain name registrar easyDNS confirmed a security breach in which attackers accessed customer personal information and AWS keys after compromising its AWS account. The breach was detected..."
date: 2026-11-30T18:09:48+05:30
tags: [cybersecurity, databreach, AWS, easyDNS, informationsecurity]
categories: ["AI", "Cybersecurity", "Data Security", "Cloud Computing", "Information Technology"]
image: "https://www.bleepstatic.com/content/hl-images/2026/11/30/easyDNS-headpic.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# easyDNS Breach Exposes Customer Data and AWS Keys via Internal System Access

Canadian domain name registrar easyDNS confirmed a security breach in which attackers accessed customer personal information and AWS keys after compromising its AWS account. The breach was detected on Thursday morning, November 26, following customer reports of unauthorized AWS key usage, according to CEO Mark E. Jeftovic.

## 🔍 Overview
The attackers gained initial access to easyDNS' systems via an internal monitoring system on Wednesday morning, November 25. Using management features within that system, they ran commands on multiple servers, copied customer database tables, and extracted AWS API keys.

## 🧩 How it works
The attack progressed in stages:

- Initial access through an internal monitoring system
- Execution of commands on multiple servers
- Exfiltration of customer database tables
- Extraction of AWS API keys

The internal monitoring system has been taken offline and the access path sealed.

## ⚙️ Key details
easyDNS notified approximately 100,000 active users on Friday and an additional 550 customers with 600+ BYOK keys plus 150 sub-account keys on Thursday morning. Exposed data includes:

| Data Type | Count | Security Note |
|-----------|-------|---------------|
| Email password hashes | 28,941 mailboxes | SHA256 hashed, not salted |
| Outbound SMTP passwords | 6,413 legacy accounts | Stored in plaintext |

Customer data exposure varies by individual and may include names, email addresses, physical addresses, phone/fax numbers, and partial billing information (last 4 digits of credit cards, expiry dates, postal codes).

## 💡 Why it matters
The exposed email password hashes are particularly vulnerable as they were SHA256 hashed without salting, making them susceptible to cracking attempts. easyDNS is forcing password resets for all users and recommending immediate rotation of AWS keys.

Customers using easyMail should change their passwords to prevent potential compromise if attackers crack the mailbox hashes. Notably, credit card numbers, easyDNS account passwords, and REST API keys were not stolen.

#cybersecurity #databreach #AWS #easyDNS #informationsecurity

---

*Source: [easyDNS data breach exposes customer personal info, AWS keys](https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys/)*
