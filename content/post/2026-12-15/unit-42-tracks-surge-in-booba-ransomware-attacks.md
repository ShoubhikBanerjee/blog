---
title: "Unit 42 Tracks Surge in Booba Ransomware Attacks"
slug: "unit-42-tracks-surge-in-booba-ransomware-attacks"
description: "Unit 42 is tracking an emerging cybercriminal cluster designated CL-CRI-1316, operating publicly under the aliases Booba Project, Booba Team, or Booba. This financially motivated group specializes in..."
date: 2026-12-15T12:09:59+05:30
tags: [Ransomware, CyberSecurity, Healthcare, Unit42, BoobaProject]
categories: ["AI", "Cybersecurity", "Ransomware", "Threat Intelligence", "Healthcare Security"]
image: "https://unit42.paloaltonetworks.com/wp-content/uploads/2026/12/05_General_Category_1505x922.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Unit 42 Tracks Surge in Booba Ransomware Attacks

Unit 42 is tracking an emerging cybercriminal cluster designated CL-CRI-1316, operating publicly under the aliases Booba Project, Booba Team, or Booba. This financially motivated group specializes in double-extortion ransomware and has rapidly gained notoriety for an aggressive operational tempo, surging from a handful of victims in the summer to nearly 100 claimed compromises by December 2026.

## 🧩 Operational Profile and Activity
Booba Project was first observed on a Tor data-leak site in late June 2026, though forensic disclosures indicate initial network intrusions began as early as May 28, 2026. After a relatively quiet period in August and September, the group ramped up significantly in October 2026. As of December 9, 2026, the group had 95 victims actively listed on its data-leak site, while broader threat intelligence trackers counted 114 cumulative claimed victims by the same date.

The group does not appear to be using ransomware-as-a-service (RaaS) operations. Researchers have found no public affiliate recruitment posts, dark web forum presence, or Telegram channels tied to the group, suggesting a private, invite-only network. No indicators link them to a nation-state; they operate strictly as a cybercriminal enterprise. Their ransom note (booba.txt) uses polite, service-oriented language rather than overt threats, signing off as "The Booba Team" and framing themselves as a firm "specializing in data decryption services."

## 🎯 Targeting and Impact
The group primarily targets organizations in the United States, accounting for roughly 70% of geographically identified victims. Additional victims have been reported in Canada, Switzerland, France, Germany, Mexico, the UK, the Russian Federation, Spain, and the Netherlands. Healthcare organizations have been the group’s most common target, comprising roughly 30% of claimed targets. Booba Project aggressively exploits resource-constrained clinical IT environments, third-party billing portals, and unsegmented networks to halt operations and exfiltrate hundreds of gigabytes of protected health information (PHI). This double extortion model could trigger mandatory HIPAA breach notifications and regulatory scrutiny, even when a ransom is paid.

Other targeted sectors include:
*   **Local government and utilities:** Over a dozen municipal and county bodies have been targeted. In late November 2026, ThreatDown reported an incident where Booba ransomware spread from a U.S. water treatment plant into a connected local government network, highlighting severe IT/OT network segmentation gaps.
*   **Education and legal:** Several school districts, a public university, and law firms have been listed on their leak site.

## ⚙️ Technical Details
*   **Initial Access:** Relies on compromised credentials (obtained from infostealer logs), exposed Remote Desktop Protocol (RDP) instances, or compromised VPN access.
*   **Lateral Movement:** Operators use RDP and Windows Management Instrumentation (WMI).
*   **File Encryption:** Encrypted files are appended with the `[.booba]` extension, accompanied by a `[booba.txt]` ransom note.
*   **Platform Support:** Primarily observed on Windows environments, but a Linux variant has also been reported.
*   **Decryptors:** There is currently no free public decryptor available for Booba ransomware.

## 💡 Defensive Measures
Defense and recovery rely on strict IT/OT network segmentation, revoking exposed session tokens/credentials, and restoring from immutable, offline backups.

#Ransomware #CyberSecurity #Healthcare #Unit42 #BoobaProject

---

*Source: [Booba Project: A New Extortion Group Targeting Healthcare](https://unit42.paloaltonetworks.com/booba-project-extortion/)*
