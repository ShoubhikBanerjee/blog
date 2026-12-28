---
title: "Microsoft to Disable SMTP Basic Authentication for Exchange Online by Early 2027"
slug: "microsoft-to-disable-smtp-basic-authentication-for-exchange-online-by-early-2027"
description: "Microsoft warned customers that it will start turning off SMTP basic authentication for Exchange Online by default in late January 2027."
date: 2026-12-28T22:12:55+05:30
tags: [Microsoft, ExchangeOnline, SMTPAuth, Security]
categories: ["AI", "Cybersecurity", "Cloud Services", "Authentication"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/28/Exchange-Online.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Microsoft to Disable SMTP Basic Authentication for Exchange Online by Early 2027

Microsoft warned customers that it will start turning off SMTP basic authentication for Exchange Online by default in late January 2027.

## 🔍 Overview
- Basic authentication (also called legacy or proxy authentication) is an HTTP‑based scheme that sends credentials in plain text to servers or services.
- Modern Authentication refers to methods that use OAuth access tokens, which cannot be reused to authenticate to resources other than those they were issued for.

## ⚙️ How it works
- With basic auth, applications transmit usernames and passwords in clear text, allowing malicious actors to steal credentials via man‑in‑the‑middle attacks over TLS or through password‑spray attempts.
- Attackers can also harvest clear‑text credentials using info‑stealing malware or social engineering.
- OAuth‑based modern auth issues short‑lived access tokens, limiting reuse and reducing exposure.

## 📅 Timeline & Key Details
- Microsoft issued its first warning in September 2019, followed by reminders in September 2021, May 2022, December 2022, and January 2026.
- Existing tenants will have SMTP AUTH disabled by default, with a self‑service exemption option for up to 50 mailboxes until March 31 2027.
- New tenants will have basic authentication unavailable by default; OAuth will be the only supported method.
- The final removal date for SMTP AUTH will be announced in the second half of next year.
- Customers who experience blocked mail flow will not receive urgent escalations because the change is planned.

## 📈 Impact & Why it matters
- Microsoft 365 General Manager Seth Patton stated that more than 99 % of password‑spray attacks leverage Basic Authentication, and over 97 % of credential‑stuffing attacks also use legacy authentication.
- Tenants that have disabled Basic Authentication have seen 67 % fewer compromises compared with those still using it.
- CISA has urged both government agencies and private‑sector organizations using Microsoft’s Exchange cloud email platform to accelerate the move away from legacy authentication without MFA to modern alternatives.
- Microsoft has already disabled basic auth in millions of tenants that were not using it and toggled off unused protocols in remaining tenants to protect against attacks targeting this insecure login scheme.

#Microsoft #ExchangeOnline #SMTPAuth #Security

---

*Source: [Microsoft to disable Exchange Online basic auth by default in January](https://www.bleepingcomputer.com/news/microsoft/microsoft-will-disable-exchange-online-basic-auth-in-january/)*
