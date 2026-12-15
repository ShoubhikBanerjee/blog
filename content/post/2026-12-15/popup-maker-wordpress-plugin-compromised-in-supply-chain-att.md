---
title: "Popup Maker WordPress plugin compromised in supply-chain attack"
slug: "popup-maker-wordpress-plugin-compromised-in-supply-chain-attack"
description: "Hackers abused the official notification feed for the Popup Maker WordPress plugin in a supply-chain attack to distribute malicious JavaScript. According to researchers at Wordfence, the incident..."
date: 2026-12-15T06:15:01+05:30
tags: [WordPress, SupplyChainAttack, Cybersecurity, PluginVulnerability]
categories: ["AI", "Cybersecurity", "Web Security", "Supply Chain Attacks"]
image: "https://www.bleepstatic.com/content/hl-images/2026/06/18/WordPress.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Popup Maker WordPress plugin compromised in supply-chain attack

Hackers abused the official notification feed for the Popup Maker WordPress plugin in a supply-chain attack to distribute malicious JavaScript. According to researchers at Wordfence, the incident impacted Popup Maker Core versions 1.17.1 through 1.24.0. The latest version of the plugin, 1.25.0, no longer includes the mechanism that retrieves remote community notices.

## 🔍 Overview

Popup Maker is a WordPress plugin that allows website owners to create customizable pop-up windows for newsletter subscriptions, promotional offers, lead generation, and announcements. The plugin has 600,000 installs and provides targeting and triggering options that control when and where pop-ups appear, such as when visitors click a button or spend a certain amount of time on a page. According to WordPress.org, roughly half of Popup Maker users are on versions below 1.25, meaning about 300,000 sites are currently exposed to the supply-chain attack.

## 🧩 How it works

The attackers poisoned the vendor-controlled notification feed with a malicious global notice, triggering JavaScript execution when an administrator opened a WordPress dashboard page displaying the notice. The JS payload, hosted on look-alike domains (wpopupmakerr[.]com), leveraged the administrator’s authenticated session to install and activate a rogue plugin that targets account credentials. The malicious plugin uploaded to target sites was disguised as ‘WP Uploads Manager’ and enabled the threat actors to add hidden administrator accounts for persistence, as well as provide PHP code execution and file management capabilities on breached websites.

Wordfence documented static analysis of the recovered loader, which included code to:
- Obtain WordPress’s plugin-upload security token
- Download an attacker-selected ZIP file
- Upload or replace the plugin
- Attempt to activate it
- Invoke its status endpoint
- Send returned credentials and a passwordless login URL to the attacker
- Write a PHP probe under wp-content/uploads when supplied with a working file-manager endpoint and token

This supply-chain technique closely resembles last week's ExtendThemes compromise, which also leveraged poisoned notification feeds to execute malicious JS code in administrators’ browsers. Although Wordfence documented both attacks, the security firm did not link them to the same threat actor.

## ⚙️ Key details

- **Impact:** Popup Maker Core versions 1.17.1 through 1.24.0.
- **First reported malicious plugin upload:** Sunday, December 13, at 23:02 UTC.
- **Malicious notice active:** Still being served on December 14 at 03:58 UTC.
- **Remediation:** Update to version 1.25.0 from outside the WordPress dashboard.

Updating to version 1.25.0 does not remove malicious plugins, rogue administrator accounts, or other remnants of a compromise. It is advisable to clear any cached malicious notices and thoroughly examine the website for unauthorized accounts and backdoors.

#WordPress #SupplyChainAttack #Cybersecurity #PluginVulnerability

---

*Source: [Hackers poison Popup Maker plugin feed to backdoor WordPress websites](https://www.bleepingcomputer.com/news/security/hackers-poison-popup-maker-plugin-feed-to-backdoor-wordpress-websites/)*
