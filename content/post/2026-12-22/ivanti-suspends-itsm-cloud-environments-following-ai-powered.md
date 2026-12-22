---
title: "Ivanti suspends ITSM cloud environments following AI-powered cyberattack"
slug: "ivanti-suspends-itsm-cloud-environments-following-ai-powered-cyberattack"
description: "Ivanti suspended all IT Service Management (ITSM) cloud environments on December 21 to respond to an AI-powered cyberattack. The malicious activity, first detected on Thursday in the Washington (WAZ)..."
date: 2026-12-22T22:07:06+05:30
tags: [Ivanti, Cybersecurity, AIAttack, Storm3429, ITSM, ARTEX]
categories: ["AI", "Cybersecurity", "AI Threats", "Incident Response", "Cloud Security"]
image: "https://www.bleepstatic.com/content/hl-images/2026/10/14/Ivanti.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Ivanti suspends ITSM cloud environments following AI-powered cyberattack

Ivanti suspended all IT Service Management (ITSM) cloud environments on December 21 to respond to an AI-powered cyberattack. The malicious activity, first detected on Thursday in the Washington (WAZ) data center region, spread to other environments around December 20 after earlier restrictions failed to contain it. Iwanti believes no zero-day exploit was involved, though the company patched a maximum-severity ITSM flaw earlier in the month that allows remote code execution.

## 🔍 Attack Vector and Attribution
Microsoft has linked this campaign to a threat group it tracks as Storm-3429. The activity involved unauthorized access and use of application credentials to access Microsoft Graph, conduct reconnaissance, search mailboxes, and establish persistent access. Ivanti customers reported that threat actors used stolen client secrets to authenticate to Microsoft Entra ID tenants. The attackers utilized AI tools, including the ARTEX penetration testing framework, to automate the attack and abuse legitimate ITSM functionality.

## 🛡️ Impact and Mitigation
Ivanti stated that the incident is isolated to the ITSM service, which is hosted in its own cloud environment. The company confirmed that the ITSM codebase is not shared with other Ivanti products, and CI/CD environments and source code are isolated from one another. Ivanti advised customers to suspend Anonymous User functionality to secure their environments and shared indicators of compromise (IOCs) to help security teams detect malicious activity.

> "We are only aware of a handful of customers whose data may have been impacted, and we have been in contact with these customers. Currently, we are not aware of any other customer data being impacted. If we determine that additional customer data was affected, we will notify impacted customers directly in line with Ivanti's contractual and legal obligations."

## ⏳ Restoration and Context
Ivanti has not provided an estimated time for restoring functionality, stating it does not want to give a date it cannot stand behind. This incident follows warnings from the US Cybersecurity and Infrastructure Security Agency (CISA) and the FBI regarding the use of AI tools, specifically the ARTEX framework, in cyberattacks against organizations worldwide. Similar advisories have been issued by the United Kingdom National Cyber Security Centre (NCSC-UK), the Canadian Centre for Cyber Security, the Google Threat Intelligence Group, and Microsoft.

| Agency/Organization | Warning Focus |
| :--- | :--- |
| CISA | Threat actors using AI tools to target federal agencies |
| FBI | Use of ARTEX AI-powered penetration testing framework |
| Microsoft | Surge of AI-enabled cyberattacks |

Breaches at the Central Intelligence Agency (CIA), the Office of the Director of National Intelligence (ODNI), and the National Geospatial-Intelligence Agency were also linked to ARTEX-powered cyberattacks.

#Ivanti #Cybersecurity #AIAttack #Storm3429 #ITSM #ARTEX

---

*Source: [Ivanti shuts down ITSM cloud services after AI-driven cyberattack](https://www.bleepingcomputer.com/news/security/ivanti-suspends-itsm-cloud-environments-after-ai-powered-cyberattack/)*
