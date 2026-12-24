---
title: "MongoDB Patches Critical Ops Manager Authentication Bypass (CVE-2026-155101)"
slug: "mongodb-patches-critical-ops-manager-authentication-bypass-cve-2026-155101"
description: "MongoDB has patched a critical authentication bypass vulnerability in its Ops Manager platform that could allow unauthenticated attackers to reset the Global Owner account password and gain full..."
date: 2026-12-24T18:08:30+05:30
tags: [MongoDB, CVE2026155101, DataSecurity, Vulnerability, OpsManager]
categories: ["AI", "Cybersecurity", "Database Management", "Vulnerability Management", "Information Security"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/24/mondogb_headpic.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# MongoDB Patches Critical Ops Manager Authentication Bypass (CVE-2026-155101)

MongoDB has patched a critical authentication bypass vulnerability in its Ops Manager platform that could allow unauthenticated attackers to reset the Global Owner account password and gain full administrative privileges. The flaw, tracked as CVE-2026-155101, affects versions 9.0.0 through 9.0.2 and 8.0.0 through 8.0.28. Attackers can register a "case-fold twin" account with Unicode character variations matching an existing admin's username, then use the password reset token to overwrite the target account's credentials without proper authentication. Taking over the Global Owner account grants full control over the Ops Manager console, enabling attackers to read or modify data across every managed organization and project, effectively locking out legitimate administrators. MongoDB released patched versions 8.0.29 and 9.0.3 to address the issue. Organizations unable to patch immediately should disable open self-registration using mms.user.invitationOnly=true, restrict console access to internal networks or VPN, and monitor logs for suspicious Unicode-named accounts or unexpected password reset events. While not actively exploited in the wild as of now, MongoDB servers have previously been targeted in data extortion attacks and exploited through other high-severity flaws like CVE-2025-14847 (MongoBleed), which CISA ordered federal agencies to patch within three weeks. Over 157,000 Internet-exposed MongoDB servers are tracked by Shodan, though the number with exposed Ops Manager consoles is unknown. Only 255 instances have been secured through the patched version so far.

![figure](https://www.bleepstatic.com/c/w/SecOps-Playbook-IR-Bundle-970.jpg)

#MongoDB #CVE-2026-155101 #DataSecurity #Vulnerability #OpsManager

---

*Source: [MongoDB warns of critical flaw enabling admin password resets](https://www.bleepingcomputer.com/news/security/critical-mongodb-ops-manager-flaw-lets-hackers-reset-admin-passwords/)*
