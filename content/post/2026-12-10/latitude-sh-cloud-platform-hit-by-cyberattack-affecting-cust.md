---
title: "Latitude.sh Cloud Platform Hit by Cyberattack Affecting Customer Database and Servers"
slug: "latitude-sh-cloud-platform-hit-by-cyberattack-affecting-customer-database-and-servers"
description: "Cloud infrastructure provider Latitude.sh has been hit by a cyberattack that caused service disruptions to its management platform and virtual machines. Following a forensic investigation, the..."
date: 2026-12-10T22:09:02+05:30
tags: [Cybersecurity, CloudInfrastructure, Latitude, DataBreach]
categories: ["AI", "Cybersecurity", "Cloud Computing", "Infrastructure Security"]
image: "https://www.bleepstatic.com/content/hl-images/2026/10/21/cloud-servers.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Latitude.sh Cloud Platform Hit by Cyberattack Affecting Customer Database and Servers

Cloud infrastructure provider Latitude.sh has been hit by a cyberattack that caused service disruptions to its management platform and virtual machines. Following a forensic investigation, the company's parent firm, Megaport, confirmed that an unauthorized actor accessed a back-office database containing customer data. Megaport has notified shareholders via an ASX filing and reported the incident to the Australian Cyber Security Centre (ACSC).

## 🔍 Incident Overview
Latitude.sh is a global cloud infrastructure provider specializing in high-performance CPU and GPU bare-metal servers, offering virtual machines, Kubernetes infrastructure, cloud storage, and computing infrastructure. The platform was acquired by the Australian technology company Megaport in November 2025 in a $300 million deal. The cyberattack prompted the company to isolate elements of the platform and suspend customer access to the API and virtual machines as a precautionary measure.

## ⚙️ Key Details
- **Server and Database Impact:** The attacker accessed a database containing customer data. Out of approximately 13,000 customer servers examined, unauthorized access was identified on 20 physical servers, with five of them confirmed as compromised. Analysis of another 3,000 servers is still pending.
- **Business and Service Impact:** The suspended virtual machines represent approximately 0.3% of Megaport's total compute revenue. Megaport's core network infrastructure and services are completely separate from Latitude's and were not impacted by the incident.
- **Current Status:** As of December 9 at 05:47 UTC, the API and customer portal were back online with limited functionality, but restoration of virtual machines had not yet started. Megaport stated that it does not expect the event to have a material impact on its operations and financial performance.
- **Attribution:** At the time of writing, no threat actor has claimed responsibility for the attack.

## 🛡️ Mitigation and Response
In response to the incident, the following steps have been implemented:
- Directly notified all customers deemed impacted by the incident.
- Restructured access by resetting all user authentication keys and credentials as a precaution.
- Enhanced internal systems monitoring.

Latitude.sh recommends that all customers immediately change their root passwords, review SSH keys for rogue additions, rotate secrets stored on servers, and monitor their environments for suspicious activity.

#Cybersecurity #CloudInfrastructure #Latitude #DataBreach

---

*Source: [Bare metal host Latitude.sh breach led to customer server hacks](https://www.bleepingcomputer.com/news/security/bare-metal-host-latitudesh-breach-led-to-customer-server-hacks/)*
