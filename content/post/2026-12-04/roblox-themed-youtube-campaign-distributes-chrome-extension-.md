---
title: "Roblox-themed YouTube campaign distributes Chrome extension malware"
slug: "roblox-themed-youtube-campaign-distributes-chrome-extension-malware"
description: "A cybersecurity campaign targeting Roblox users has promoted malicious Chrome extensions through hundreds of YouTube videos, leading viewers to download extensions that delivered information-stealing..."
date: 2026-12-04T22:07:22+05:30
tags: [Cybersecurity, Malware, ChromeExtensions, Roblox, InformationStealer]
categories: ["AI", "Cybersecurity", "Malware Analysis", "Browser Security"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/04/Roblox.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Roblox-themed YouTube campaign distributes Chrome extension malware

A cybersecurity campaign targeting Roblox users has promoted malicious Chrome extensions through hundreds of YouTube videos, leading viewers to download extensions that delivered information-stealing malware.

## 🔍 Overview

Researchers at Check Point identified a large-scale distribution network leveraging YouTube to spread malicious browser extensions. The campaign utilized 820 videos posted across 253 channels, which collectively accumulated at least 3 million views. Approximately one-third of these channels had been compromised and featured content unrelated to gaming.

## 🧩 How it works

The videos advertised tools for running multiple Roblox accounts, adding shaders, or copying games and character clothing to trick players into visiting malicious sites. Links to the malware-distribution sites appeared in video descriptions or pinned comments. When linked domains were flagged as malicious, operators updated the URLs on YouTube to direct viewers to new download locations.

Users landing on these sites would see instructions for downloading and installing the Chrome extension after enabling Developer mode, a setting that allows adding extensions not vetted by Google. Some extensions supported executing commands on the victim’s browser issued directly from a command-and-control (C2) server, returning results to the attacker.

A Windows launcher variant was also discovered, delivered through the ‘Multi Roblox Manager’ extension. This variant uses the ClickFix tactic to trick users into executing a command that installs an additional component collecting cookies from profiles and browsers other than Chrome. The same launcher may also download infostealer malware that targets browser data, takes screenshots, and replaces cryptocurrency addresses copied to the clipboard.

## ⚙️ Key details

The malware targets session cookies, email accounts, messaging data, social media accounts, and AI service accounts. It can also capture data entered on website forms, including passwords, payment card details, and cryptocurrency wallet recovery phrases. Among the AI services targeted are ChatGPT, Claude, and Gemini.

Check Point's report lists eight malicious extensions hosted on domains with names related to the Roblox ecosystem:

| Extension Name | Domain |
|----------------|--------|
| Multi Roblox Account 1.0.0 | multirbx[.]pro |
| Multi Roblox Manager 2.4.8 | multiroblox[.]cc |
| Multi Roblox Manager 2.3.0 | rbxmulti[.]app, rbxmulti[.]guru |
| OMNIRBX 3.1.0 | omnirbx[.]cc |
| BloxShade 1.0.0 | bloxshade[.]vip |
| RobloxMulti 1.0.0 | robloxmulti[.]pro |
| Rbxnity 2.5.0 | rbxnity[.]com |
| RoMulti | romulti[.]app |

All 62 samples analyzed by researchers contained code for exfiltrating cookies, with 14 of them focusing only on Roblox cookies. Researchers also found signs of AI use in the campaign, including an ‘AGENTS.md’ file bundled with one extension containing instructions for an AI coding agent, and a website code comment resembling a brief for copying a competitor’s design.

#Cybersecurity #Malware #ChromeExtensions #Roblox #InformationStealer

---

*Source: [Hackers use 820 YouTube videos to spread Roblox-themed malware](https://www.bleepingcomputer.com/news/security/hackers-use-820-youtube-videos-to-spread-roblox-themed-malware/)*
