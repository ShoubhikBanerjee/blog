---
title: "Jamf Threat Labs Discovers LawfulRAT macOS Info-Stealing Malware"
slug: "jamf-threat-labs-discovers-lawfulrat-macos-info-stealing-malware"
description: "Researchers at Jamf Threat Labs discovered LawfulRAT, a new Rust-based macOS info-stealing malware that mimics system components to let operators control infected computers and remotely manipulate..."
date: 2026-12-09T18:13:32+05:30
tags: [macOS, LawfulRAT, Malware, Cybersecurity, JamfThreatLabs]
categories: ["AI", "Cybersecurity", "macOS Security", "Malware Analysis"]
image: "https://www.bleepstatic.com/content/hl-images/2026/05/18/Apple.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Jamf Threat Labs Discovers LawfulRAT macOS Info-Stealing Malware

Researchers at Jamf Threat Labs discovered LawfulRAT, a new Rust-based macOS info-stealing malware that mimics system components to let operators control infected computers and remotely manipulate installed browsers.

## 🔍 Overview

LawfulRAT was identified by researchers at Jamf Threat Labs, a team focused on defending the Apple ecosystem against threats. The researchers named the malware after a label in its encrypted strings describing its remote capabilities as a "lawful support session" feature.

Delivery and packaging details include:
- Disguised as a TradingView tool, using its logo as its icon.
- Packed as a 3.2 MB DMG file containing the `SystemInstall.app` entry.
- Supports both Intel-based and Apple Silicon Macs.
- Is neither digitally signed nor notarized.

## 🧩 How it works

Once launched, LawfulRAT copies itself under `~/Library/Application Support/com.apple.updateservice/core` and establishes persistence through multiple mechanisms:

| Mechanism | Function |
| --- | --- |
| LaunchAgent | Starts the malware at login |
| Modification to .zshrc | Launches the malware with new terminal sessions |
| Global Git hooks | Executes the malware during checkout, commit, and merge operations |
| Second LaunchAgent | Runs a repair script every five minutes to check integrity and restore removed components |

The malware communicates with two Cloudflare-proxied relay domains using a WebSocket tunnel, while a separate tunnel handles interactive remote control.

Its most distinctive feature is creating an invisible virtual display that lets operators interact with applications while hiding the activity from the user. If creating the virtual display fails, a fallback mechanism positions application windows outside the visible screen area.

LawfulRAT also uses the Chrome DevTools Protocol (CDP) to remotely control Chromium-based browsers launched with copies of victims' browser profiles. This allows operators to:
- Navigate websites
- Inject cookies
- Execute JavaScript
- Take screenshots
- Interact with authenticated accounts from the victim's machine and IP address

## ⚙️ Key capabilities

LawfulRAT supports extensive information theft and system surveillance, including:
- Browser credentials, cookies, payment card details, and authentication tokens.
- Keychain and password manager data.
- Cryptocurrency wallets, as well as Ledger and Trezor wallet recovery phrases.
- Databases from messaging apps and documents.
- SSH keys, AWS credentials, and Git credentials.
- Phishing for macOS passwords.
- Keylogging and clipboard monitoring to replace wallet addresses.
- Screenshots, along with webcam and microphone feed capture.

## 💡 Related threats

Malware abusing CDP is a common technique that has been observed across multiple platforms:

| Malware | Operating System |
| --- | --- |
| XCSSET | macOS |
| AmnesiaStealer | macOS |
| msaRAT | Windows |
| Chaes | Windows |

![figure](https://www.bleepstatic.com/images/news/u/1220909/2026/December/recording.jpg)

#macOS #LawfulRAT #Malware #Cybersecurity #JamfThreatLabs

---

*Source: [New macOS malware hides remote access behind virtual display](https://www.bleepingcomputer.com/news/security/new-macos-malware-hides-remote-access-behind-virtual-display/)*
