---
title: "Supply-Chain Attack Targets Eight ExtendThemes WordPress Plugins"
slug: "supply-chain-attack-targets-eight-extendthemes-wordpress-plugins"
description: "A supply-chain attack has compromised the notification feeds of eight WordPress plugins developed by ExtendThemes, potentially affecting 225,000 installations. Attackers leveraged an output-escaping..."
date: 2026-12-09T12:07:43+05:30
tags: [WordPress, CyberSecurity, SupplyChainAttack, ExtendThemes, Wordfence]
categories: ["AI", "Cybersecurity", "Web Development", "Software Supply Chain"]
image: "https://www.bleepstatic.com/content/hl-images/2026/09/03/wordpress.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Supply-Chain Attack Targets Eight ExtendThemes WordPress Plugins

A supply-chain attack has compromised the notification feeds of eight WordPress plugins developed by ExtendThemes, potentially affecting 225,000 installations. Attackers leveraged an output-escaping flaw to inject malicious JavaScript, which could be used to create unauthorized administrator accounts.

## 🧩 How it works
The attack exploited the remote notification API used by the plugins to display promotional messages in the WordPress dashboard. By modifying these feeds, attackers injected unescaped content that executed arbitrary JavaScript in the browsers of logged-in administrators. The exploit utilized a hidden, broken image; when the browser attempted to render this image, the 'onerror' event triggered the execution of the malicious script. Researchers noted that this process generates telltale HTTP 404 requests to '/wp-admin/x' in server logs.

## ⚙️ Key details
While eight plugins were identified as affected, exploitation was only confirmed for the 'Kubio' plugin. When triggered, the malicious code performed the following actions:
- Created new administrator-level accounts with randomly generated credentials.
- Installed a malicious plugin masquerading as 'WP Object Cache Extension' version 1.1.3 by 'CachePress Team'.

## 🚀 Availability
Wordfence researchers were alerted to the attack on December 6, 2024, by security researcher Théophile Bellintani. Following notification from Wordfence, the WordPress.org Plugins team removed all eight affected plugins from its catalog. ExtendThemes subsequently released version 2.9.5.1 of its plugins, which includes a security fix for remote notifications. As of the time of writing, the vendor has not confirmed that the malicious notifications have been removed from its endpoints, nor has it published an official statement regarding the incident.

#WordPress #CyberSecurity #SupplyChainAttack #ExtendThemes #Wordfence

---

*Source: [ExtendThemes supply chain attack creates rogue WordPress admins](https://www.bleepingcomputer.com/news/security/extendthemes-supply-chain-attack-creates-rogue-wordpress-admins/)*
