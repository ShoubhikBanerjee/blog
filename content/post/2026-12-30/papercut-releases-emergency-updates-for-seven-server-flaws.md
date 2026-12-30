---
title: "PaperCut Releases Emergency Updates for Seven Server Flaws"
slug: "papercut-releases-emergency-updates-for-seven-server-flaws"
description: "PaperCut has released emergency security updates for its NG and MF print management software to address seven flaws, some of which were exploited in zero-day, AI-assisted attacks against..."
date: 2026-12-30T06:07:13+05:30
tags: [PaperCut, Cybersecurity, Vulnerabilities, Patch]
categories: ["AI", "Cybersecurity", "Software Updates", "Vulnerabilities"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/29/papercut.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# PaperCut Releases Emergency Updates for Seven Server Flaws

PaperCut has released emergency security updates for its NG and MF print management software to address seven flaws, some of which were exploited in zero-day, AI-assisted attacks against internet-exposed servers.

## 🧩 How it works

- Attackers chained up to four flaws in multiple steps to achieve remote code execution on target systems.
- The security issues were identified through analysis of a small number of public-facing PaperCut server attacks, vulnerabilities found through the Anthropic Threats team’s assistance, and Attack Delta’s analysis.
- PaperCut did not specify which four of the seven flaws were leveraged in the observed attacks.

## ⚙️ Key details

The following flaws have been addressed in versions 26.0.8 and 25.0.15:

| CVE Identifier | Description | Severity (CVSS) |
| --- | --- | --- |
| CVE-2026-160619 | Remote code execution via Java deserialization of untrusted data | Critical (9.2) |
| CVE-2026-160620 | Privilege escalation via improper Unicode handling | Critical (9.2) |
| CVE-2026-160621 | Arbitrary code execution via insufficient restrictions on card number conversion scripts | High (7.5) |
| CVE-2026-160616 | Unauthorized modification of restricted configuration settings by non-privileged users | High (7.1) |
| CVE-2026-160617 | Exposure of sensitive configuration settings through an external API | High (7.1) |
| CVE-2026-150054 | Authorization bypass and unauthorized account creation via insecure authentication token generation | Medium (6.3) |
| CVE-2026-160618 | Arbitrary file writes via insufficient scan destination validation | Medium (5.9) |

## 🚀 Availability

- All previously released versions of PaperCut NG and MF across Windows, Linux, and macOS are affected.
- Clients running versions 24.x and earlier should move to a supported release of the 25.x or 26.x branches.
- PaperCut Hive, PaperCut Pocket, Mobility Print, and Print Deploy are unaffected by the above flaws.
- PaperCut has not disclosed details about the attackers or the exact number of targeted organizations.

## 💡 Why it matters

- PaperCut urges customers to prioritize patching.
- Administrators are recommended to block inbound internet access until updates are installed and verified, prioritize internet-facing installations, and check all servers for signs of compromise.
- Provided indicators of compromise (IoCs) include rogue account names, unauthorized scan actions, configuration changes, unexpected JAR files, outbound connections to specific IP addresses, and server log modifications.
- Where compromise is suspected, administrators are advised to completely wipe and rebuild the Application Server and restore a clean backup.

![figure](https://www.bleepstatic.com/c/w/CTOGuide-to-AI_970.jpg)

#PaperCut #Cybersecurity #Vulnerabilities #Patch

---

*Source: [PaperCut patches seven flaws exploited in zero-day attacks](https://www.bleepingcomputer.com/news/security/papercut-patches-seven-flaws-exploited-in-zero-day-attacks/)*
