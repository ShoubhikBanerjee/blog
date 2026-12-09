---
title: "LLM-assisted attacks compromise three Apereo CAS servers"
slug: "llm-assisted-attacks-compromise-three-apereo-cas-servers"
description: "A threat actor used an LLM-assisted attack framework to compromise three organizations running Apereo Central Authentication Service (CAS), an open-source single sign-on (SSO) solution. The campaign,..."
date: 2026-12-09T06:16:07+05:30
tags: [CrowdStrike, ApereoCAS, LLM, Cybersecurity, SpelInjection]
categories: ["AI", "Cybersecurity", "Threat Intelligence", "Identity Management", "AI in Cybersecurity"]
image: "https://www.bleepstatic.com/content/hl-images/2026/10/09/robot-hacker.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# LLM-assisted attacks compromise three Apereo CAS servers

A threat actor used an LLM-assisted attack framework to compromise three organizations running Apereo Central Authentication Service (CAS), an open-source single sign-on (SSO) solution. The campaign, which took place between October 4 and 9, targeted a U.S. logistics company, a multinational insurance company, and a U.S. insurance company.

## 🔍 Overview

According to cybersecurity company CrowdStrike, the attacks lasted up to three hours and were executed at machine speed using techniques and tooling adapted to each specific environment. While all three attacks succeeded in compromising the Apereo CAS servers and stealing sensitive authentication material, some subsequent attempts to expand access failed.

Signs of AI usage in the campaign included:
- Commands executed at sub-second intervals
- Rapid adaptation to failures
- Systematic testing of multiple alternative attack pathways in quick succession
- Increasingly refined reconnaissance and credential harvesting across successive intrusions

## 🧩 How it works

The likely initial vector was an unauthenticated Spring Expression Language (SpEL) injection vulnerability in Apereo CAS that allows remote code execution. CrowdStrike explains that this vulnerability has no assigned CVE ID, which made it harder for vulnerability scanners and patch management programs to detect or prioritize.

Although no CVE ID was assigned, Apereo released CAS version 7.3.8.3 on September 8—nearly a month before the observed attacks—to address the flaw. The vendor notes in its security bulletin that the bug was discovered almost entirely through AI analysis.

## ⚙️ Key details

The impact of the compromise varied by organization, with attackers exfiltrating specific authentication secrets and attempting to expand their foothold:

| Target | Actions Taken |
| :--- | :--- |
| U.S. logistics firm | Dumped the LDAP directory, changed four account passwords, generated SSO tickets for six applications, and attempted a container escape |
| Global insurance firm | Exfiltrated approximately 9,000 TOTP seeds, Kerberos keytabs, SAML signing keys, and OAuth/JWT signing material, enabling potential authentication forgery and MFA bypass |
| U.S. insurance firm | Reverse-engineered a proprietary encryption component in under six minutes, decrypted credentials, accessed Active Directory, performed Kerberoasting against six service accounts, extracted a LAPS password, and stole a wildcard TLS certificate's private key |

## 💡 Why it matters

The theft of authentication secrets is particularly damaging, as it could enable attackers to bypass MFA protections, impersonate users, and gain access to federated applications. CrowdStrike did not establish whether the attackers attempted to use the stolen secrets.

System administrators are recommended to:
- Update Apereo CAS to version 7.3.8.3 or later
- Restrict outbound access from CAS instances
- Monitor for anomalous child processes spawned by the Java CAS process

#CrowdStrike #ApereoCAS #LLM #Cybersecurity #SpelInjection

---

*Source: [AI-assisted hackers stole auth secrets in Apereo CAS attacks](https://www.bleepingcomputer.com/news/security/ai-assisted-hackers-stole-auth-secrets-in-apereo-cas-attacks/)*
