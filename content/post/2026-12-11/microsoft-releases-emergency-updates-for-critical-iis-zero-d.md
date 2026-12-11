---
title: "Microsoft Releases Emergency Updates for Critical IIS Zero-Day Vulnerability"
slug: "microsoft-releases-emergency-updates-for-critical-iis-zero-day-vulnerability"
description: "Microsoft has released emergency out-of-band security updates to patch a new critical vulnerability in Internet Information Services (IIS), tracked as CVE-2026-105519, which attackers have exploited..."
date: 2026-12-11T12:10:48+05:30
tags: [Cybersecurity, Microsoft, IIS, ZeroDay, SecurityUpdate]
categories: ["AI", "Cybersecurity", "Software Updates", "Server Security"]
image: "https://www.bleepstatic.com/content/hl-images/2024/01/26/microsoft-red-header.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Microsoft Releases Emergency Updates for Critical IIS Zero-Day Vulnerability

Microsoft has released emergency out-of-band security updates to patch a new critical vulnerability in Internet Information Services (IIS), tracked as CVE-2026-105519, which attackers have exploited in zero-day attacks. Discovered during the investigation of another critical IIS vulnerability, this security flaw allows remote, unauthenticated attackers to exploit servers without user interaction.

## 🔍 Overview

Internet Information Services (IIS) is Microsoft's web server software used to host websites, web applications, and services on Windows and Windows Server systems. During an investigation into CVE-2026-142748 (also known as "NemesIIS"), Microsoft identified a separate vulnerability affecting IIS. To protect customers, Microsoft accelerated the development and release of an out-of-band security update to address the issue.

## 🧩 How it works

The vulnerability, CVE-2026-105519, has a CVSS score of 8.1 and is caused by an improper path-equivalence resolution weakness in IIS.

* **Attack Vector**: Unauthenticated attackers can exploit the flaw remotely by using specially crafted network requests. No user interaction is required.
* **Prerequisites**: Exploitation requires targeted applications to use ASP.NET Forms authentication and configuration-based access restrictions on servers.
* **Impact**: Depending on the application's configuration, attackers could exploit the flaw to bypass access restrictions, access sensitive information and protected functionality, cause denial-of-service conditions, or execute code remotely.

## ⚙️ Key details

The table below outlines the two recent IIS vulnerabilities addressed in the cumulative updates:

| Vulnerability | Alias | CVSS Score | Key Requirements and Triggers |
| :--- | :--- | :--- | :--- |
| CVE-2026-105519 | None | 8.1 | Requires ASP.NET Forms authentication and configuration-based access restrictions; triggered by improper path-equivalence resolution |
| CVE-2026-142748 | NemesIIS | Not specified | Critical remote code execution vulnerability patched as part of December 2026 Patch Tuesday updates |

## 🚀 Mitigation and Availability

Microsoft is recommending immediate action and has provided the following guidance for administrators:

* **Cumulative Update**: The emergency updates are cumulative and include fixes for both CVE-2026-142748 (NemesIIS) and CVE-2026-105519, allowing administrators to install both in a single update. Microsoft warns that systems are not protected until the server restart is complete.
* **WAF Rule Alternative**: Organizations already using Azure Front Door can add a custom Web Application Firewall (WAF) rule to block attacks while deploying the security updates.
* **Machine Key Investigation**: Microsoft advises administrators to investigate potentially compromised IIS servers running classic ASP.NET on .NET Framework for the theft of ASP.NET machine keys. Attackers could use stolen machine keys to maintain access even after updates are installed.

#Cybersecurity #Microsoft #IIS #ZeroDay #SecurityUpdate

---

*Source: [Microsoft releases emergency patch for new IIS zero-day exploited in attacks](https://www.bleepingcomputer.com/news/security/microsoft-releases-emergency-patch-for-new-iis-zero-day-exploited-in-attacks/)*
