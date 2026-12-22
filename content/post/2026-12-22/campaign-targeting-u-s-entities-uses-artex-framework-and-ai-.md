---
title: "Campaign Targeting U.S. Entities Uses ARTEX Framework and AI Agents"
slug: "campaign-targeting-u-s-entities-uses-artex-framework-and-ai-agents"
description: "An operation believed to serve China’s interests is using the ARTEX offensive framework to target U.S. semiconductor makers, federal organizations, and media entities. Okta Threat Intelligence tracks..."
date: 2026-12-22T18:09:56+05:30
tags: [Cybersecurity, AIAgents, Okta, ThreatIntelligence]
categories: ["AI", "Cybersecurity", "AI Agents", "Threat Intelligence"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/21/chip-fab.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Campaign Targeting U.S. Entities Uses ARTEX Framework and AI Agents

An operation believed to serve China’s interests is using the ARTEX offensive framework to target U.S. semiconductor makers, federal organizations, and media entities. Okta Threat Intelligence tracks this activity cluster as O-UNC-103, noting overlaps with the Chinese threat group Vapor Panda, though attribution confidence is not high.

![Timeline](https://www.bleepstatic.com/images/news/u/1220909/2026/December/timeline.jpg)

## 🔍 Overview

According to Okta, the attacks began in early November targeting the semiconductor industry, shifted to media and publishing entities, and showed activity on December 11. The complete list of indicators of compromise (IoCs) is available through the threat intelligence reports. Targeted sectors include:

- Semiconductor designers, foundries, and hardware suppliers
- Semiconductor and data center software providers
- Rare earth mineral suppliers
- AI and quantum computing investment firms
- U.S. federal regulators
- Think tanks and political organizations
- Telecommunications providers
- Research institutions
- U.S. and UK media organizations

## 🧩 How it works

- Initial access was achieved through exposed valid account credentials or API/session tokens, likely stolen via malware or supply-chain attacks.
- Compromises involved common identity misconfigurations, such as unintended multi-factor authentication (MFA) bypass conditions or broken access control in targeted web applications.
- The most common feature in all compromise events was a threat actor possessing compromised credentials for highly privileged accounts.
- In every successful intrusion where a password was provided, MFA wasn’t required by policy.
- After establishing access, AI agents created new accounts for persistence and reset passwords and MFA factors on privileged accounts to lock out legitimate administrators.
- Attackers attempted to harvest additional OAuth client secrets and probed web applications for common OAuth 2.0 misconfigurations, including open redirects, insecure grant types, and improper JWT signature validation by APIs.

## ⚙️ Key details

- Attackers accessed Microsoft 365, cloud management consoles, developer tools, CI/CD systems, databases, and VPNs (focusing on clients commonly used in China).
- Reports highlight clear signs of AI use in the attacks, such as sessions initiated on one operating system and completed on another within seconds.
- Okta did not name any victimized or targeted entities or confirm whether any data was stolen in the attacks.

![figure](https://www.bleepstatic.com/images/news/u/1220909/2026/December/timeline.jpg)

#Cybersecurity #AIAgents #Okta #ThreatIntelligence

---

*Source: [AI-powered ARTEX attacks target US chipmakers, federal agencies](https://www.bleepingcomputer.com/news/security/ai-powered-artex-attacks-target-us-chipmakers-federal-agencies/)*
