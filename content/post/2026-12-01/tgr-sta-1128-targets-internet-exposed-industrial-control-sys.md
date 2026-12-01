---
title: "TGR-STA-1128 targets internet-exposed industrial control systems with logic manipulation"
slug: "tgr-sta-1128-targets-internet-exposed-industrial-control-systems-with-logic-manipulation"
description: "A group identified as TGR-STA-1128 (aka CyberAv3ngers, Storm-0784) has been identified as the actor behind a sustained campaign targeting internet-exposed industrial control systems (ICS). The group..."
date: 2026-12-01T12:07:23+05:30
tags: [Cybersecurity, OTSecurity, ICS, ThreatIntel, CriticalInfrastructure]
categories: ["AI", "Cybersecurity", "Industrial Control Systems", "Threat Intelligence", "Critical Infrastructure"]
image: "https://unit42.paloaltonetworks.com/wp-content/uploads/2026/11/08_Cybercrime_Category_1920x900-1.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# TGR-STA-1128 targets internet-exposed industrial control systems with logic manipulation

A group identified as TGR-STA-1128 (aka CyberAv3ngers, Storm-0784) has been identified as the actor behind a sustained campaign targeting internet-exposed industrial control systems (ICS). The group targets water, wastewater, and energy organizations in the U.S. and the UK, relying on programmable logic controllers (PLCs) and other endpoints being internet-facing.

## 🔍 Overview
Research conducted by the OT Threat Research Lab in partnership with Siemens ProductCERT highlights the group's evolution over 18 months. This period saw a shift from highly visible human-machine interface (HMI) defacement to the manipulation of safety controls. The campaign involved hands-on-keyboard interference with the control and safety logic governing physical processes, a method noted for relying solely on PLCs being internet-facing.

## 🧩 How it works
The actors employed a methodical, multi-vendor campaign targeting internet-exposed devices across major manufacturers. Specific technical actions observed include:
- Extracting device project files
- Modifying and deleting project logic, including add-on instructions (AOIs)
- Manipulating values presented on HMI as well as supervisory control and data acquisition (SCADA) displays
- Modifying and rewriting underlying control and safety logic, which degraded alarm mechanisms and induced a loss of view and control

## ⚙️ Key details
An automated Cortex Xpanse analysis of one host documented a deliberate, staged assembly of ICS protocol capability over roughly 11 weeks. This included opening ports associated with commercially available engineering workstations, operational protocols, and generic OT protocols such as OPC-UA on a TGR-STA-1128-controlled virtual private server (VPS). The host went dark within days of the corresponding CISA advisory.

The actor relies on a consistent set of servers leased from European VPS providers to stage and operate the campaign:

| Provider | AS Number |
| :--- | :--- |
| BelCloud | AS44901 |
| Ultahost | AS214036 |
| MivoCloud | AS39798 |
| CDNEXT/Datacamp | AS212238 |
| WorldStream | AS49981 |
| M247 | AS9009 |

Within the BelCloud 88.80.150[.]0/24 block, the host 88.80.150[.]200 had been under the actor's control since January 2024, more than two years before the associated public advisory. Certificate analysis places actor activity on this block as early as February 2024. At least one node, 185.225.17[.]225 (MivoCloud), remains active as of late September and is tied to targeting port 44818.

## 💡 Why it matters
Unlike earlier TGR-STA-1128 operations, recent threat activity marks a significant escalation from late-2023 opportunistic attacks that posted splash-screen defacements of OT systems with ideological messages. The group transitioned from a single-vendor footprint into multi-vendor industrial control system tooling over the 18-month period of February 2025–August 2026, posing serious physical safety consequences through the degradation of alarm mechanisms and loss of control.

#Cybersecurity #OTSecurity #ICS #ThreatIntel #CriticalInfrastructure

---

*Source: [The Evolution of CyberAv3ngers Water and Wastewater Systems Targeting](https://unit42.paloaltonetworks.com/cyberav3ngers-ics-attacks/)*
