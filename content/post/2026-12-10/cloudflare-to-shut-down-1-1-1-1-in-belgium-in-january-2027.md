---
title: "Cloudflare to Shut Down 1.1.1.1 in Belgium in January 2027"
slug: "cloudflare-to-shut-down-1-1-1-1-in-belgium-in-january-2027"
description: "On January 2, 2027, Cloudflare will stop offering its public DNS resolver 1.1.1.1 to users in Belgium, following a court order from the French-speaking Commercial Court of Brussels directed at online..."
date: 2026-12-10T18:17:30+05:30
tags: [Cloudflare, DNS, Belgium, InternetPolicy, Censorship, PublicResolver]
categories: ["AI", "Networking", "Internet Policy", "DNS & Infrastructure", "Legal & Regulatory"]
image: "https://blog.cloudflare.com/_emdash/api/media/file/01M9E8ZEER4PJ46S9DE2ACYX06.png"
author: "Shoubhik Banerjee"
draft: false
---

# Cloudflare to Shut Down 1.1.1.1 in Belgium in January 2027

On January 2, 2027, Cloudflare will stop offering its public DNS resolver 1.1.1.1 to users in Belgium, following a court order from the French-speaking Commercial Court of Brussels directed at online infringement. The decision means Belgian organizations and individuals still relying on 1.1.1.1 will find themselves unable to access websites or applications, without explanation.

## 🔍 Overview

The French-speaking Commercial Court of Brussels, at the request of rightsholders DAZN and The 12th Player, directed Cloudflare, Google, and Cisco to block access to allegedly infringing websites through each company's public DNS resolver and imposed penalties of €100,000 per day of noncompliance. Cloudflare states that blocking websites through 1.1.1.1 would require fundamental changes to its service that are both unworkable and deeply problematic. The company has appealed the underlying court order and says it will continue to fight against these sorts of blocking efforts.

## ⚙️ Key details

| Entity | Role |
|---|---|
| French-speaking Commercial Court of Brussels | Issued the blocking order |
| DAZN, The 12th Player | Rightsholders who requested the blocking |
| Cloudflare, Google, Cisco | Directed to block via their public DNS resolvers |
| €100,000 per day | Penalty for noncompliance |

The matter began in March 2025, when a court issued an ex parte order without Cloudflare's involvement; Cloudflare was notified weeks later in April. For over a year, Cloudflare challenged the mandate, presenting expert reports and other evidence supporting its position that it should not be required to rearchitect a public DNS resolver like 1.1.1.1 for content blocking. While Cloudflare initially kept the penalties at bay, fines are set to begin accruing in January before the appeal of the order can be heard. Facing €100,000 penalties per day of noncompliance, Cloudflare has stated it has no choice but to shut down 1.1.1.1 in Belgium.

## 🧩 How it works

Starting on January 2, 2027, Cloudflare will take steps to stop serving 1.1.1.1 to users in Belgium. Specifically, 1.1.1.1 will stop answering requests from clients with IP addresses geolocated to Belgium. If a user with a Belgian-geolocated IP address attempts to use 1.1.1.1, Cloudflare will respond with a DNS error instead of a valid answer.

## 💡 Why it matters

Cloudflare notes that 1.1.1.1 is a free global public DNS resolver designed for privacy, speed, and security, offered by Cloudflare, Google, Cisco, Quad9, and others. In Belgium, data shows 1.1.1.1 is used across the country by home users on every major Internet provider, and on the networks of government bodies, hospitals, universities, rail and energy operators, banks, and EU institutions. The same dynamic recently forced Quad9 to exit France; Cloudflare states it is taking the same step in Belgium. Those in Belgium who continue to rely on 1.1.1.1 will lose access to websites and applications without any explanation at the point of the DNS error.

#Cloudflare #DNS #Belgium #InternetPolicy #Censorship #PublicResolver

---

*Source: [Cloudflare’s forced withdrawal of 1.1.1.1 from Belgium](https://blog.cloudflare.com/1111-withdrawal-from-belgium/)*
