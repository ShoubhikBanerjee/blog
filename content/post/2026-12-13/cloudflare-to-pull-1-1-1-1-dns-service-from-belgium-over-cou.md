---
title: "Cloudflare to Pull 1.1.1.1 DNS Service from Belgium Over Court Order"
slug: "cloudflare-to-pull-1-1-1-1-dns-service-from-belgium-over-court-order"
description: "Cloudflare announced it will withdraw its free public DNS resolver 1.1.1.1 from Belgium on **January 2 2027** after a Belgian court ordered the company to block access to copyright‑infringing..."
date: 2026-12-13T22:07:43+05:30
tags: [Cloudflare, DNS, Belgium]
categories: ["AI", "Internet Infrastructure", "Cybersecurity", "Legal Issues"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/11/cloudflare-belgium.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Cloudflare to Pull 1.1.1.1 DNS Service from Belgium Over Court Order

Cloudflare announced it will withdraw its free public DNS resolver 1.1.1.1 from Belgium on **January 2 2027** after a Belgian court ordered the company to block access to copyright‑infringing websites and threatened daily fines.

## 🔍 Overview
- Cloudflare launched the 1.1.1.1 resolver in 2018 to offer fast, secure, privacy‑focused DNS resolution.
- A Commercial Court of Brussels order, requested by rights holders **DAZN** and **The 12th Player**, requires the resolver to block infringing sites and imposes penalties of up to **€100,000 per day** for non‑compliance.
- The order was first issued in **March 2025** and Cloudflare was notified in **April 2025**.

## ⚙️ Key Details
- Cloudflare has previously challenged similar blocking mandates in **Germany, France, and Portugal** and won.
- The company has appealed the Belgian order but says withdrawal is the only viable way to avoid the daily fines while the appeal proceeds.
- The same order also targets other public DNS operators:

| Resolver | IP Addresses |
|----------|--------------|
| Google Public DNS | 8.8.8.8, 8.8.4.4 |
| Cisco OpenDNS | 208.67.222.222, 208.67.220.220 |

## 📅 Timeline
- **March 2025** – Court order issued.
- **April 2025** – Cloudflare receives notification.
- **2025‑2026** – Cloudflare challenges the mandate, submits expert reports, and engages rights holders.
- **January 2 2027** – Planned shutdown of 1.1.1.1 in Belgium.

## 🛠️ Technical Impact
- Users in Belgium will lose access to **legitimate, non‑infringing websites**, potentially including government agencies, hospitals, universities, banks, railways, energy operators, and EU institutions.
- IoT devices with hard‑coded DNS settings (routers, thermostats, sensors) could become inoperable unless manufacturers push updates before the cutoff date.
- Inaccurate IP geolocation may cause **disruptions for users outside Belgium** as well.
- Cloudflare has notified the **Centre for Cybersecurity Belgium (CCB)** to help warn affected users.

## ⚖️ Legal Context
- The court’s penalty is **up to €100,000 per day** for each day the blocking requirement is not met.
- Cloudflare’s statement: “*For over a year, we’ve challenged the mandate, presenting expert reports and other evidence to support our position that we should not be required to rearchitect a public DNS resolver like 1.1.1.1 for content blocking*.”
- Further comment: “*We also tried talking directly to the rights holders to seek suspension of the penalties while this matter is litigated. While we initially kept the penalties at bay, fines are now set to begin accruing in January before our appeal of the order can be heard*.”
- The withdrawal mirrors a similar move by **Quad9**, which left France after a court ordered it to block sports‑piracy domains, citing technical infeasibility and privacy concerns.

## 💡 Why It Matters
- The case highlights the tension between **national copyright enforcement** and the **technical design and privacy guarantees** of global DNS services.
- It raises broader questions about the feasibility of **country‑specific DNS blocking** and its impact on essential internet services and IoT ecosystems.

#Cloudflare #DNS #Belgium

---

*Source: [Cloudflare to stop its 1.1.1.1 DNS service in Belgium on January 2](https://www.bleepingcomputer.com/news/security/cloudflare-to-stop-its-1111-dns-service-in-belgium-on-january-2/)*
