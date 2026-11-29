---
title: "Webz.io Launches Self-Service Cyber APIs for Dark Web Monitoring"
slug: "webz-io-launches-self-service-cyber-apis-for-dark-web-monitoring"
description: "Webz.io has introduced a suite of self-service cyber APIs designed to help organizations identify security exposures and investigate dark-web activity surrounding their digital assets. The new..."
date: 2026-11-29T22:08:58+05:30
tags: [Webzio, DarkWeb, CyberSecurity, APIs, ThreatIntelligence]
categories: ["AI", "Cybersecurity", "Threat Intelligence", "APIs", "Security Operations"]
image: "https://www.bleepstatic.com/content/posts/2026/11/26/webz-dark-web-monitoring-apis-v2.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Webz.io Launches Self-Service Cyber APIs for Dark Web Monitoring

Webz.io has introduced a suite of self-service cyber APIs designed to help organizations identify security exposures and investigate dark-web activity surrounding their digital assets. The new platform provides programmatic access to threat intelligence without requiring specialist query syntax or prior cyber threat intelligence experience.

## 🔍 Overview
The service comprises five distinct APIs that cover domain mentions, breached accounts, stolen sessions, and non-human identities. These tools allow security teams to search breached databases, credential combo lists, and infostealer logs for records associated with verified domains. Additionally, a specific service answers questions using cited dark-web posts, generating report-style responses that users can request in everyday language.

## 🧩 How it works
Developers interact with Webz.io over HTTPS to receive structured results, typically in JSON format. Applications can schedule requests and route relevant data into SIEM or case-management systems. For more advanced workflows, the Dark Web Answers API can be connected to an assistant or agent through the Model Context Protocol (MCP), supporting follow-up research through conversation.

The specific capabilities are distributed across the following API modules:

*   **Data Breach Monitoring API**: Searches breached databases and credential lists. Teams can search by email domain (finding accounts using the company's email addresses), login domain (finding credentials used to access applications), or both. Results include login URLs, exposure types, timestamps, and breach or device context.
*   **MFA Bypass Monitoring API**: Focuses on session and authentication cookies taken by infostealer malware. These records can allow access without a new MFA challenge depending on session controls. The API identifies the service host, browser, cookie type, and expiration details, alongside infection and device context.
*   **Non-Human Identity (NHI) API**: Detects exposed machine credentials across cloud, development, and AI services. Coverage includes API keys, OAuth and personal access tokens, refresh tokens, cloud access keys, session tokens, and private keys. Evidence includes the detected service, source file, and infected-device details. Secret values are masked by default; access to unmasked values or raw logs requires specific permissions.
*   **Dark Web Monitoring API**: Retrieves posts referencing verified domains from hacking forums, underground marketplaces, ransomware and leak sites, and Telegram. Returns include source and thread details, timestamps, and author or extracted entity information.
*   **Dark Web Answers API**: Provides report-style answers to natural language questions with citations to supporting dark-web posts. Sensitive data is censored in self-service, pay-as-you-go responses.

## ⚙️ Key details
*   **Input Methods**: Users can query by email domain, login domain, or natural language questions.
*   **Output Format**: Structured JSON with available login URLs, exposure types, timestamps, and context metadata.
*   **Security Controls**: Non-human identity secret values are masked by default. Unmasked access and source-file information depend on the user's plan and permissions.
*   **Integration**: Supports routing to SIEM or case-management systems and connects to agents via MCP.

## 🚀 Availability
Accounts are provisioned with $5 in free API credits every month. Additional usage is available through a pay-as-you-go model.

![figure](https://www.bleepstatic.com/images/news/security/w/webz.io/self-service-dark-web-api/data-breaches-api.jpg)

![figure](https://www.bleepstatic.com/images/news/security/w/webz.io/self-service-dark-web-api/mfa-bypass-api.jpg)

#Webz.io #DarkWeb #CyberSecurity #APIs #ThreatIntelligence

---

*Source: [Webz.io launches self-service dark web APIs with free monthly credits](https://www.bleepingcomputer.com/news/security/webzio-launches-self-service-dark-web-apis-with-free-monthly-credits/)*
