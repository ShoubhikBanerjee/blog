---
title: "F5 Vulnerabilities in BIG‑IP APM, AI Guardrails, AI Red Team Exposed in Zero‑Day Attacks"
slug: "f5-vulnerabilities-in-bigip-apm-ai-guardrails-ai-red-team-exposed-in-zeroday-attacks"
description: "F5 Networks has warned that several vulnerabilities affecting its BIG‑IP APM, AI Guardrails, and AI Red Team products have been exploited in the wild, prompting urgent patching."
date: 2026-12-11T18:15:43+05:30
tags: [F5, Cybersecurity, ZeroDay, CVE, AI]
categories: ["AI", "Cybersecurity", "Network Security", "Artificial Intelligence", "Security Vulnerabilities"]
image: "https://www.bleepstatic.com/content/hl-images/2026/10/19/F5-headpic.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# F5 Vulnerabilities in BIG‑IP APM, AI Guardrails, AI Red Team Exposed in Zero‑Day Attacks

F5 Networks has warned that several vulnerabilities affecting its BIG‑IP APM, AI Guardrails, and AI Red Team products have been exploited in the wild, prompting urgent patching.

## 🔍 Overview
- CISA added CVE-2026-145717 and CVE-2026-144435 to its catalog of actively exploited vulnerabilities and ordered federal agencies to secure their systems within two weeks.
- The vulnerabilities have already been used in the wild before patching.
- Shadowserver currently tracks more than 14,600 BIG‑IP APM instances exposed online.

## 🧩 How it Works
- BIG‑IP APM (Access Policy Manager) is an access management proxy solution that secures access to networks, applications, cloud, and APIs.
- AI Guardrails and AI Red Team are enterprise AI security products that block runtime attacks, prevent data leaks, enforce compliance policies, and stress‑test AI systems.
- The BIG‑IP APM flaw (CVE-2026-145717) affects instances with a configured VDI profile and allows unprivileged attackers to gain remote code execution.
- The AI Guardrails and Red Team vulnerability (CVE-2026-144435) lets high‑level admin access exploit it to gain access to HTTP services on the local network in low‑complexity SSRF attacks.

## ⚙️ Key Details
| CVE | Affected Product | Exploit Impact |
|-----|------------------|----------------|
| CVE-2026-145717 | BIG‑IP APM | Remote code execution via VDI profile |
| CVE-2026-144435 | AI Guardrails / AI Red Team | SSRF to local HTTP services, high‑level admin needed |

## 🚀 Availability
Customers should install the latest software releases that address these security issues.

## 💡 Why it Matters
- F5 serves more than 23,000 customers worldwide, including 80% of the Fortune Global 500 and 48 of Fortune 50 companies.
- Vulnerabilities are often targeted by cybercriminals and state-backed threat groups to breach networks, map internal servers, hijack devices, deploy data‑wiping malware, and steal documents.
- Shadowserver tracks 14,600 exposed instances, but no data on patches or honeypots.

![figure](https://www.bleepstatic.com/images/news/u/1109292/2026/Internet-exposed-F5-BIG-IP-APM-instances.jpg)

#F5 #Cybersecurity #ZeroDay #CVE #AI

---

*Source: [F5 warns of BIG-IP APM, AI security zero-days exploited in attacks](https://www.bleepingcomputer.com/news/security/f5-patches-big-ip-apm-ai-security-flaws-exploited-as-zero-days/)*
