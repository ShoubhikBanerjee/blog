---
title: "GTA VI launch triggers wave of sophisticated cybercrime lures"
slug: "gta-vi-launch-triggers-wave-of-sophisticated-cybercrime-lures"
description: "GTA VI launched on November 19, and by December 1, it had become a widely exploited cybercrime lure. A 10-minute search surfaced 36 unique malicious and highly suspicious domains related to the game,..."
date: 2026-12-07T22:12:04+05:30
tags: [GTA6, CyberSecurity, Malware, Phishing, InfoStealer]
categories: ["AI", "Cybersecurity", "Malware Analysis", "Social Engineering", "Threat Intelligence"]
image: "https://www.bleepstatic.com/content/posts/2026/12/07/gaming-consoles.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# GTA VI launch triggers wave of sophisticated cybercrime lures

GTA VI launched on November 19, and by December 1, it had become a widely exploited cybercrime lure. A 10-minute search surfaced 36 unique malicious and highly suspicious domains related to the game, ranging from fake cloud gaming platforms to credential phishing sites.

## 🕵️‍♂️ Overview of Threats
The variety of attack vectors included:
- Fake cloud gaming platforms.
- Cryptocurrency presale scams.
- Fake PC installers serving real malicious downloads.
- Credential phishing.
- Subscription scams and card harvesters.
- Infostealers and remote access tools.
- A 59-account GitHub operation.

## 💳 Credit Card Harvesting
The most sophisticated example identified is goyexa[.]com, registered just 12 days prior to the analysis. It functions as a full fake cloud gaming platform titled “Play GTA VI on iPhone, Android & Windows via Cloud,” offering three monthly subscription tiers with a Black Friday promotion at $6.99, $12.99, and $22.99.

| Domain | Key Characteristics |
| :--- | :--- |
| goyexa[.]com | Serves a 47.5 MB APK; acts as a credit card harvester; accepts cards and crypto via OxaPay. |
| giocagta[.]cloud | Italian-language site; advertises sessions for €5–€20; requests payment to crypto wallets; uses video loops. |

The APK download button on goyexa[.]com claims to download from “Google Play” but serves the file directly from the site. Reverse engineering revealed the app collects the cardholder’s full name, complete card number, expiry date, and CVC through a custom form. This raw data is transmitted via `Api.post("/order/card", ...)` to its backend at `https://goyexa[.]com/appapi`, bypassing payment processors like Stripe. After exfiltration, the app displays a “card unavailable” screen to steer victims toward cryptocurrency payments.

The Italian-language site giocagta[.]cloud, registered on November 24, advertises cloud gaming sessions and walks visitors through buying Bitcoin using Revolut. Examination of the site’s code found four prerecorded gameplay videos presented as a live stream, with a developer comment stating: “fake live: everyone sees the same point of the video, like a live broadcast.” Visitors have no control over the game, and payment instructions tell operators to insert their own wallet addresses.

## ⚙️ Malicious PC Installers
The domain playgtaonpc[.]com presents a fake GTA VI PC installer branded “LEONIDA.SYS.” It claims to offer a “200 MB native build for Windows and macOS” and publishes fake SHA-256 hashes to simulate legitimacy. The download delivers a 192 MB ZIP containing a fake installer with a progress bar cycling through messages like “Connecting to Rockstar Games…” and “Downloading Leonida assets….”

- The installer is built with Electron and contains malicious instructions buried in heavily scrambled JavaScript.
- It contacts an attacker-controlled server to download additional malware and execute commands.
- Attackers repurpose legitimate files from Ankama’s Dofus game to load malicious code, hiding components in a directory called `.abra`.
- The ZIP file, executable, and bundled DLLs had zero detections on VirusTotal.

## 💡 Enterprise Impact
A single fake GTA VI installer can give an attacker an employee's saved work passwords and active Microsoft 365 session cookies, which can bypass multi-factor authentication (MFA). This turns a gamer's infected PC into an employer's problem by exposing corporate credentials.

![figure](https://www.bleepstatic.com/images/news/security/f/flare/gta6/goyexa.jpg)

![figure](https://www.bleepstatic.com/images/news/security/f/flare/gta6/payment-screen.jpg)

#GTA6 #CyberSecurity #Malware #Phishing #InfoStealer

---

*Source: [Grand Theft Access: How GTA VI Became a Lure in a Cybercrime Ecosystem](https://www.bleepingcomputer.com/news/security/grand-theft-access-how-gta-vi-became-a-lure-in-a-cybercrime-ecosystem/)*
