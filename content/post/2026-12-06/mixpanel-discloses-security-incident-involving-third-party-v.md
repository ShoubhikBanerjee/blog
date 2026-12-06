---
title: "Mixpanel Discloses Security Incident Involving Third-Party Vulnerability"
slug: "mixpanel-discloses-security-incident-involving-third-party-vulnerability"
description: "Analytics platform Mixpanel has disclosed a new security incident after threat actors exploited a vulnerability in third-party software to gain unauthorized access to its systems. In a security..."
date: 2026-12-06T22:07:20+05:30
tags: [Mixpanel, SecurityBreach, ThreatActors, DataSecurity, ThirdPartyRisk]
categories: ["AI", "Information Security", "Cybersecurity", "Incident Response", "Data Privacy"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/05/mixpanel-header.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Mixpanel Discloses Security Incident Involving Third-Party Vulnerability

Analytics platform Mixpanel has disclosed a new security incident after threat actors exploited a vulnerability in third-party software to gain unauthorized access to its systems. In a security update published Friday, Mixpanel said the incident began earlier this week and impacted a subset of its customers.

## 🔍 Incident Details

Mixpanel stated: "The investigation, which is supported by outside cybersecurity experts, has determined that the issue stemmed from a vulnerability in third-party, open-source software used by our web application, which has since been addressed."

Key facts about the incident include:
- The company did not disclose which specific software vulnerability was exploited.
- The number of customers impacted has not been disclosed.
- It has not been confirmed what data, if any, was exposed.

## ⚙️ Company Response

In response to the incident, Mixpanel took the following precautionary and remedial actions:
- Patched the vulnerability.
- Blocked the attackers' access.
- Signed out all users.
- Rotated internal credentials.
- Disabled project API secret authentication for its export and query APIs, which now accept only service accounts for authentication.
- Revoked access for third-party applications connected through OAuth.
- Purged cached content to ensure that exposed data was no longer accessible.

The company says it has directly notified customers whose accounts were found to be affected and is warning them to be alert for phishing emails requesting credentials or payment.

## 📉 Context and History

This incident comes just over a year after Mixpanel suffered a data breach in November 2025 following an SMS phishing attack. That breach impacted several companies, including OpenAI and cryptocurrency portfolio tracker CoinTracker.

In December 2025, adult video platform PornHub was also extorted by the ShinyHunters extortion gang using historical analytics data allegedly stolen from Mixpanel. However, Mixpanel disputed that the data was stolen from its systems during the November breach.

When contacted by BleepingComputer, Mixpanel declined to answer specific questions about the current incident, including what vulnerability was exploited, how many customers were affected, and whether any data was stolen.

#Mixpanel #SecurityBreach #ThreatActors #DataSecurity #ThirdPartyRisk

---

*Source: [Mixpanel discloses new security breach impacting customers](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/)*
