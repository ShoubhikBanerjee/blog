---
title: "Critical vBulletin RCE Flaw Patched Before Public Disclosure"
slug: "critical-vbulletin-rce-flaw-patched-before-public-disclosure"
description: "A critical remote code execution vulnerability in vBulletin forum software has been identified and patched. The flaw, dubbed vBulletin2Shell, allows unauthenticated attackers to execute PHP functions..."
date: 2026-12-04T06:10:02+05:30
tags: [vBulletin, Cybersecurity, RCE, Vulnerability, PHP]
categories: ["AI", "Cybersecurity", "Vulnerability Management", "Web Security", "Software Development"]
image: "https://www.bleepstatic.com/content/hl-images/2026/07/28/vbulletin.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Critical vBulletin RCE Flaw Patched Before Public Disclosure

A critical remote code execution vulnerability in vBulletin forum software has been identified and patched. The flaw, dubbed vBulletin2Shell, allows unauthenticated attackers to execute PHP functions or OS commands with a single request to the vulnerable server.

## 🔍 Overview

The vulnerability, tracked as CVE-2026-137330, was discovered by security researcher Duarte Santos and assigned a 9.3 critical severity score. It impacts vBulletin versions before 6.2.2 Patch Level 1, 6.2.3 Patch Level 1, and 6.2.4 Patch Level 1. Although its popularity has decreased, vBulletin is commercial software that still powers tens of thousands of online forums by providing threaded discussions, membership management, private messaging, and moderation tools.

## 🧩 How it works

Santos explained that the flaw stems from insecure PHP deserialization. vBulletin processes data from an unauthenticated attacker without restricting which PHP objects it can create. The researcher demonstrated that this allows command execution with the web server account’s permissions, with the command output returned in the response. This level of access could allow attackers to access the forum’s configuration file and, through it, database records including private messages between forum users, email addresses, and password hashes.

## ⚙️ Key details

- **Fix Deployment:** A fix was deployed in security releases (Patch Level 1) for vBulletin versions 6.2.4, 6.2.3, and 6.2.2 on November 19, 2026. This occurred two weeks before the security issue was disclosed publicly.
- **Proof-of-Concept:** Santos published a proof-of-concept (PoC) exploit for CVE-2026-137330.
- **Additional Vulnerabilities:** The researcher privately reported six other vulnerabilities impacting vBulletin. Two were identified as unauthenticated data disclosure flaws involving private messages (CVE-2026-137328 and CVE-2026-137329), which were also patched in the November 19 updates. The status of the other four fixes is unclear.
- **Exploitation Status:** As of writing, no active in-the-wild exploitation of this issue has been reported.

## 💡 Why it matters

Forum administrators are advised to apply the security updates as soon as possible. For those who cannot install the patch immediately, Santos recommends using a web application firewall (WAF) to block POST requests to `/ajax/render/contententry_editor`. The rule should also block `routestring=ajax/render/contententry_editor` in both the query string and the request body, as vBulletin accepts that alternate routing format. Historical context shows vBulletin instances were targeted in May 2025 for CVE-2025-48827, and in July 2026, researcher Egidio Romano published a PoC for another critical RCE flaw, CVE-2026-61511.

#vBulletin #Cybersecurity #RCE #Vulnerability #PHP

---

*Source: [Critical vBulletin flaw lets attackers run commands without logging in](https://www.bleepingcomputer.com/news/security/critical-vbulletin-flaw-lets-attackers-run-commands-without-logging-in/)*
