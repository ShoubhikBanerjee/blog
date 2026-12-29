---
title: "Citrix CEM breach stole credentials and API keys via Apache Axis flaw"
slug: "citrix-cem-breach-stole-credentials-and-api-keys-via-apache-axis-flaw"
description: "Citrix warned customers that attackers breached its Endpoint Management cloud service on Christmas Eve, stealing sensitive data including credentials and API keys. The incident involved an..."
date: 2026-12-29T22:07:55+05:30
tags: [Citrix, EndpointManagement, DataBreach, SecurityVulnerability, CVE202690436]
categories: ["AI", "Cybersecurity", "Enterprise IT", "Data Breach", "Cloud Security"]
image: "https://www.bleepstatic.com/content/hl-images/2026/10/09/Citrix.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Citrix CEM breach stole credentials and API keys via Apache Axis flaw

Citrix warned customers that attackers breached its Endpoint Management cloud service on Christmas Eve, stealing sensitive data including credentials and API keys. The incident involved an unauthorized access to the production environment of Citrix Endpoint Management (CEM), a service formerly known as XenMobile used by IT teams to manage corporate and employee-owned devices.

## 🔍 Overview

On Monday, Citrix stated that hackers gained access to the CEM cloud production environment after breaching a CEM cloud server by exploiting an Apache Axis vulnerability tracked as CVE-2026-90436. This allowed the attackers to access service credentials, customer databases, and backup data.

## ⚙️ Key Details

* **Vulnerability Exploited:** Apache Axis vulnerability (CVE-2026-90436).
* **Attack Vector:** The same security flaw was chained with an N-central zero-day in attacks targeting N-able N-central servers the previous month.
* **Data Stolen:** User names, email addresses, mobile numbers, device details (including location history), directory and gateway settings, credentials, tokens, certificates, and keys configured in the service.
* **Remediation:** Citrix revoked the attacker's access, rebuilt the CEM cloud environment on new servers, rotated Citrix-managed secrets, and notified affected customers. The company patched the CEM cloud service to remove the vulnerable component and issued a patch for XenMobile Server.

## 💡 Why It Matters

Citrix advised all CEM cloud service users to take immediate defensive actions, including:
* Rotate access tokens and API keys configured in CEM.
* Renew or replace certificates associated with each CEM instance.
* Reset Active Directory and Microsoft Entra ID credentials provisioned to or through CEM.
* Change passwords set in device policies, including Wi-Fi and VPN passwords.
* Review all devices and accounts enrolled and provisioned through CEM for suspicious activity since December 24, 2026.
* Warn users to watch for targeted phishing attacks that may use their name, email address, or mobile number.

#Citrix #EndpointManagement #DataBreach #SecurityVulnerability #CVE-2026-90436

---

*Source: [Citrix discloses breach, urges customers to rotate credentials](https://www.bleepingcomputer.com/news/security/citrix-urges-customers-to-rotate-api-keys-access-tokens-after-cloud-breach/)*
