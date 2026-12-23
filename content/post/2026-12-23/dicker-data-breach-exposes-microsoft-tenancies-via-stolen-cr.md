---
title: "Dicker Data Breach Exposes Microsoft Tenancies via Stolen Credentials"
slug: "dicker-data-breach-exposes-microsoft-tenancies-via-stolen-credentials"
description: "A cybersecurity breach at Dicker Data exposed several Microsoft Cloud Solution Provider (CSP) management environments, allowing attackers to access customer tenancies."
date: 2026-12-23T12:07:02+05:30
tags: [Cybersecurity, MicrosoftAzure, IncidentResponse, CloudSecurity]
categories: ["AI", "Cybersecurity", "Cloud Computing", "Incident Response", "Microsoft Azure"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/22/DickerData.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Dicker Data Breach Exposes Microsoft Tenancies via Stolen Credentials

A cybersecurity breach at Dicker Data exposed several Microsoft Cloud Solution Provider (CSP) management environments, allowing attackers to access customer tenancies.

## 🔍 Overview
- Intrusion occurred between December 19 and 20.
- Targeted 62 tenancies managed by 53 partners.
- Attackers accessed several of these tenancies; no evidence of data theft or loss.

## 🧩 Attack Method
- Attackers used stolen credentials to sign in to the environments used to administer partners' Microsoft services.
- They bypassed multi‑factor authentication (MFA) by using Temporary Access Passes (TAP), a Microsoft sign‑in feature.
- TAP is a time‑limited passcode issued by an authorized Microsoft Entra ID administrator, allowing sign‑in without the usual authentication method.
- Abuse of TAPs is a documented security risk; Microsoft Defender offers detection mechanisms and alerts for suspicious TAP‑based sign‑ins.
- Attackers used delegated administrative access to create user accounts, assign administrator privileges, and reset user passwords in the affected tenancies.

## ⚙️ Response
- Dicker Data revoked active sessions and rotated account credentials.
- Temporarily disabled TAP creation and tightened administrative controls.
- The incident did not affect its internal systems, billing platform, or website.

## 💡 Recommendations
- Attackers may have established persistent access via rogue admin accounts or application registrations.
- Affected companies are advised to conduct additional investigations.
- Partners not yet notified should audit their Microsoft tenants for unauthorized accounts, privilege changes, application registrations, password resets, and authentication setting changes.

## 📊 Indicators of Compromise
| Indicator | Example / Details |
|-----------|------------------|
| Usernames | Prefixes zz, zed, or gdapops followed by 4‑ or 5‑digit numbers (e.g., zzpt7046, zz7906probe, zedop7619, gdapops10758) |
| Azure CLI | Application ID 04b07795-8ddb-461a-bbee-02f9e1bf7b46 |
| IP Ranges | 38.179.74.0/24, 149.126.93.0/24, 154.64.155.0/24 |
| User Agents | python-requests/2.34.2, Python-urllib/3.12, curl/7.88.1, curl/8.21.0, Mozilla/5.0 (X11; Linux x86_64; rv:120.0) Gecko/20100101 Firefox/120.0

#Cybersecurity #MicrosoftAzure #IncidentResponse #CloudSecurity

---

*Source: [Hackers breach Microsoft Cloud Partner environments at Dicker Data](https://www.bleepingcomputer.com/news/security/hackers-breach-microsoft-cloud-partner-environments-at-dicker-data/)*
