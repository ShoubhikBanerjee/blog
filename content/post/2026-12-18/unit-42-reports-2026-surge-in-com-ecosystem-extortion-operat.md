---
title: "Unit 42 Reports 2026 Surge in Com-Ecosystem Extortion Operations"
slug: "unit-42-reports-2026-surge-in-com-ecosystem-extortion-operations"
description: "Unit 42 researchers identified a surge in identity-centric extortion operations across six criminal activity clusters affiliated with The Com ecosystem during 2026."
date: 2026-12-18T22:09:11+05:30
tags: [Cybersecurity, ThreatIntelligence, IdentitySecurity, DataExfiltration, Extortion]
categories: ["AI", "Cybersecurity", "Threat Intelligence", "Identity Management", "Incident Response"]
image: "https://unit42.paloaltonetworks.com/wp-content/uploads/2026/12/12_Cloud_cybersecurity_research_Overview_1920x900-4.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Unit 42 Reports 2026 Surge in Com-Ecosystem Extortion Operations

Unit 42 researchers identified a surge in identity-centric extortion operations across six criminal activity clusters affiliated with The Com ecosystem during 2026.

## 🔍 Overview
Throughout 2026, Unit 42 tracked multiple operational offshoots that evolved from the original CL-CRI-1116 cluster. These groups target global organizations across various sectors, with victims spanning multiple industries, including financial services, healthcare, high technology, manufacturing, professional, and legal services.

## 🧩 Key Details
Unit 42 tracks these six clusters separately due to differences in their infrastructure, tooling, and operational patterns:

| Cluster ID | Designation |
| :--- | :--- |
| CL-CRI-1116 | BlackFile/Redact |
| CL-CRI-1147 | Pink |
| CL-CRI-1192 | Helix |
| CL-CRI-1182 | Falcon |
| CL-CRI-1264 | Vortex |
| CL-CRI-1274 | Cinder |

In early 2026, Unit 42 researchers reviewed an intrusion at a multinational infrastructure services organization, attributing it to CL-CRI-1116 (BlackFile) with moderate confidence.

## ⚙️ Attack Methodology
These operations feature similar tradecraft and targeting, focusing heavily on identity weaknesses. The observed techniques include:
- Help-desk vishing and IT impersonation
- AiTM phishing and SSO/session theft
- Multi-factor authentication (MFA) tampering and session persistence
- Cloud and SaaS application discovery
- Cross-application access and privilege expansion
- Automated search, collection, and bulk data exfiltration
- Financial extortion without data encryption

Two specific intrusions highlighted in the research involved:
- Stealing OAuth tokens and hijacking authenticated sessions.
- Endpoint-to-cloud lateral movement using authentication data harvested by a malicious browser extension.

## 💡 Why It Matters
Unit 42 reported that identity weaknesses played a role in 89% of its 2025 incident-response cases, while 65% involved identity-based initial access techniques. Additionally, Google Threat Intelligence Group (GTIG) tracks some Com-affiliated activity as UNC6671.

#Cybersecurity #ThreatIntelligence #IdentitySecurity #DataExfiltration #Extortion

---

*Source: [The Com’s Identity-Centric Extortion Operations Are Using Cloud-Enabled Lateral Movement](https://unit42.paloaltonetworks.com/identity-extortion-cloud-lateral-movement/)*
