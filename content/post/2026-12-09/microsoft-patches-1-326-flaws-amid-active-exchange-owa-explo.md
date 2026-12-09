---
title: "Microsoft patches 1,326 flaws amid active Exchange OWA exploitation"
slug: "microsoft-patches-1-326-flaws-amid-active-exchange-owa-exploitation"
description: "Microsoft released its closing Patch Tuesday update for 2026, addressing 1,326 vulnerabilities in Windows and related software. The update was the second-largest in the company's history, driven by..."
date: 2026-12-09T12:07:43+05:30
tags: [Microsoft, PatchTuesday, Exchange, Security, Vulnerability, CVE]
categories: ["AI", "Cybersecurity", "Software Updates", "Enterprise IT", "Vulnerability Management"]
author: "Shoubhik Banerjee"
draft: false
---

# Microsoft patches 1,326 flaws amid active Exchange OWA exploitation

Microsoft released its closing Patch Tuesday update for 2026, addressing 1,326 vulnerabilities in Windows and related software. The update was the second-largest in the company's history, driven by an increasing volume of security fixes.

## 🧩 Actively Exploited Exchange Flaw

Microsoft warned that attackers are actively exploiting a critical, unpatched cross-site scripting bug in Outlook Web Access (CVE-2026-145693).

*   **Vulnerability:** The bug allows attackers to read or send email from vulnerable Exchange Server mailboxes.
*   **Attack Vector:** An attacker sends an email containing a malicious script to an Exchange Server, hoping the user will view it via Outlook on the Web.
*   **Impact:** Once the email is viewed, the attacker can read or send mail as the victim.

## ⚙️ Mitigation Details and Side Effects

Microsoft has re-enabled a temporary mitigation previously used for a July zero-day (CVE-2026-42897) but has not provided a date for a permanent fix. Admins must manually check mitigation status on each server, as the mitigation does not re-enable automatically after being blocked.

| Side Effect | Impact |
| :--- | :--- |
| Printing calendars | Stops working from Outlook Web Access |
| Inline images | May not display |
| Published calendars | May return an HTTP 500 error |
| OWACalendar.Proxy | Health check may show as unhealthy |

Exchange Server 2016 and 2019 will not receive a fix, and Microsoft advised treating them as permanently vulnerable.

## 📈 Other Notable Vulnerabilities

*   **CVE-2026-139934:** An actively exploited Azure API Management vulnerability with a 9.8 CVSS score. A fix has been issued, but stolen API credentials require rotation.
*   **CVE-2026-145705:** A patch for the "iisbleed" vulnerability, which allows simple extraction of secrets like web.config from Microsoft IIS servers.
*   **Scale:** The update included 105 Microsoft-rated "critical" vulnerabilities, which allow remote control of systems with little user interaction.

## 💡 AI Influence on Patch Volume

Microsoft credits advancements in artificial intelligence for a recent increase in the volume of security patches. Tenable noted that while the monthly average of roughly 1,269 CVEs is high, the number of vulnerabilities actually impacting most organizations remains comparatively smaller. Projections suggest that if recent rates continue, 2027 could see between 12,000 and 15,000 CVEs patched.

#Microsoft #PatchTuesday #Exchange #Security #Vulnerability #CVE

---

*Source: [Microsoft Patches 1,300+ Flaws, Warns of Exchange Zero-Day](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/)*
