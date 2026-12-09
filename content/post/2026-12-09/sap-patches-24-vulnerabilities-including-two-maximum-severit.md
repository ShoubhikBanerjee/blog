---
title: "SAP Patches 24 Vulnerabilities Including Two Maximum-Severity Flaws"
slug: "sap-patches-24-vulnerabilities-including-two-maximum-severity-flaws"
description: "SAP released its December security updates addressing 24 vulnerabilities, including two maximum-severity issues rated 10/10 on the CVSS scale affecting Commerce Cloud and Kyma API Gateway, plus five..."
date: 2026-12-09T18:13:32+05:30
tags: [SAP, Security, Vulnerability, Patch, CVE, Enterprise]
categories: ["AI", "Cybersecurity", "Software Security", "Enterprise Software", "Vulnerability Management"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/09/SAP.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# SAP Patches 24 Vulnerabilities Including Two Maximum-Severity Flaws

SAP released its December security updates addressing 24 vulnerabilities, including two maximum-severity issues rated 10/10 on the CVSS scale affecting Commerce Cloud and Kyma API Gateway, plus five critical-severity flaws across multiple products.

## 🔍 Overview
- SAP issued December security updates covering 24 total vulnerabilities.
- Two vulnerabilities received the maximum CVSS severity rating of 10/10.
- SAP rated these maximum-severity issues as exploitable in low-complexity attacks that do not require user interaction.
- Five additional critical-severity flaws were patched in Web Dispatcher, Commerce Cloud, SAP HANA, Cloud SDK for JavaScript OpenAPI Generator, and SEEBURGER BIS software.

## 🧩 Key Vulnerabilities
| CVE ID | Component | Severity | Description |
|---|---|---|---|
| CVE-2026-120171 | Commerce Cloud | 10/10 (Maximum) | Configuration issue allowing unauthenticated attackers to access internal components and perform unauthorized operations including content modifications, with high impact on Confidentiality, Integrity, and Availability. |
| CVE-2026-120164 | Kyma API Gateway | 10/10 (Maximum) | Authorization weakness when API rules overlap, leaving internal routes accessible without authentication; unauthenticated attackers can send specially crafted requests to reach protected functionality, read sensitive backend data, and modify records, with high impact on Confidentiality and Integrity (no Availability impact). |

## ⚙️ Additional Critical Flaws
- Five critical-severity vulnerabilities were also addressed this month:
  - Code injection flaws
  - Memory corruption flaws
  - Improper certificate validation flaws
- Affected products: Web Dispatcher, Commerce Cloud, SAP HANA, Cloud SDK for JavaScript OpenAPI Generator, SEEBURGER BIS software.

## 📜 Recent Exploitation History
- These maximum-severity flaws continue a pattern of 10/10 security issues patched by SAP in recent months:
  - August: CVE-2026-58231 in Commerce Cloud (flagged as actively exploited days after patch)
  - September: CVE-2026-44756 (OVERPASS) - memory corruption in SAP Kernel
  - October: CVE-2026-89111 - OAuth2 SSRF vulnerability affecting multi-tenant BTP applications
  - November: Four maximum-severity flaws including ICM2SHELL (CVE-2026-76964 and CVE-2026-89126) memory corruption issues and PROXYGATE (CVE-2026-89103) pre-auth remote code execution
- CISA has tagged 14 SAP security flaws as exploited in the wild since November 2021, three of which were abused in ransomware attacks.

## 💡 Why It Matters
- Commerce Cloud (formerly SAP Hybris) is an e-commerce platform used by high-profile global brands and large retailers to manage online stores.
- Kyma API Gateway is a Kubernetes module that helps securely expose microservice workloads within SAP's Business Technology Platform (BTP) cloud PaaS.
- SAP serves 99 of the 100 largest companies worldwide and reported revenues exceeding €36 billion in fiscal year 2025.
- The low-complexity, no-user-interaction exploit characteristics of the maximum-severity flaws increase urgency for patching.

#SAP #Security #Vulnerability #Patch #CVE #Enterprise

---

*Source: [SAP patches max severity flaws in Commerce Cloud, API Gateway](https://www.bleepingcomputer.com/news/security/sap-patches-max-severity-flaws-in-commerce-cloud-api-gateway/)*
