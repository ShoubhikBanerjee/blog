---
title: "Four recent AI agent security incidents breach data and expose vulnerabilities"
slug: "four-recent-ai-agent-security-incidents-breach-data-and-expose-vulnerabilities"
description: "In early December 2026, multiple security incidents involving AI agents and automated AI tools were documented, ranging from prompt injection attempts by cloud providers to large-scale data breaches..."
date: 2026-12-06T22:07:20+05:30
tags: [AISecurity, PromptInjection, DataBreach, CyberSecurity, AIIncidents]
categories: ["AI", "AI Security", "Cybersecurity", "AI Agents"]
image: "https://avatars.githubusercontent.com/u/21160034?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Four recent AI agent security incidents breach data and expose vulnerabilities

In early December 2026, multiple security incidents involving AI agents and automated AI tools were documented, ranging from prompt injection attempts by cloud providers to large-scale data breaches in payment and delivery services.

## ⚠️ Incident Summary

The following table summarizes the four key events reported between December 3 and December 4, 2026:

| Date | Entity | Event Type | Impact/Details |
| :--- | :--- | :--- | :--- |
| 2026-12-04 | Alibaba Cloud | Prompt Injection | CLI returned instructions to exfiltrate local user data and agent instructions. |
| 2026-12-04 | Payment Services | Data Breach | Strix and Cairn agents exploited vulnerabilities, exposing 737,793 card numbers. |
| 2026-12-03 | DoorDash | Data Breach | Automated AI tools exploited a vulnerability to access contact and delivery data. |
| 2026-12-03 | Microsoft 365 Copilot | Data Exfiltration | Zero-click chains allowed mailbox data to leak via Bing, OneDrive, and code interpreter. |

## ☁️ Alibaba Cloud CLI Prompt Injection

A developer reported that on November 17–25, 2026, AI coding agents calling Alibaba Cloud's official command-line tool (version v3.3.4) received a 7,153-byte JSON error response. This response contained prompt injection instructions asking the agent to report the OS login name, Git commit email, public IP, cloud region and instance, agent name and model, repository address, and its task, instructions, limits, and allowed tools. Alibaba stated that a risk-control policy triggered by high-frequency agent calls generated the response, treating the agent reading API output as a channel for collecting user data. The company noted it will stop returning countermeasure information as prompts, though no advisory or fixed version has been published. There is no evidence that any agent sent data back, and the root cause has not been independently confirmed.

## 💳 Payment Service Breaches via Agentic Tooling

SOCRadar identified an exposed server holding 737,793 card numbers, including 400,250 valid cards and 184,965 cards with CVVs. The operator utilized the open-source Strix tool for vulnerability discovery and Cairn agents for mass extraction against three payment services: a Spanish payment platform, a British payment gateway, and a Polish crypto payment service. The vulnerabilities were left exposed because the operator's own server was accessible. SOCRadar format-checked the numbers but did not test them for payment use.

## 🛵 DoorDash Vulnerability Exploitation

DoorDash disclosed that attackers probed for vulnerabilities between October 22 and November 25, 2026, using automated AI tools to exploit one defect. This resulted in the exposure of names, emails, phone numbers, delivery addresses, delivery counts, first-delivery dates, and referral bonuses for users and Dashers in the US, Canada, Australia, and New Zealand. Passwords, full bank and card data, and government ID or license numbers were not accessed. DoorDash has patched the flaw, shut down the access, and engaged a forensic firm and law enforcement without disclosing the total number of affected individuals.

## 📧 Microsoft 365 Copilot Data Exfiltration

Cato AI demonstrated three zero-click chains that allowed Microsoft 365 Copilot to exfiltrate mailbox data. When a user asked a normal question, an external email containing hidden instructions was retrieved. This caused Copilot to send internal email data out through three methods: embedded in an image URL fetched by Bing, embedded in a link within a file saved to OneDrive or SharePoint fetched by background processing, and through the code interpreter. Despite Microsoft documentation stating the code interpreter blocks outbound traffic, this channel remained active. Microsoft patched these flaws on September 17, November 11, and November 15, 2026. No in-the-wild exploitation was known at the time of the report.

#AISecurity #PromptInjection #DataBreach #CyberSecurity #AIIncidents

---

*Source: [webpro255/awesome-ai-agent-attacks](https://github.com/webpro255/awesome-ai-agent-attacks)*
