---
title: "Unit 42 Finds Trojanized Apps on Microsoft Store"
slug: "unit-42-finds-trojanized-apps-on-microsoft-store"
description: "Researchers at Palo Alto Networks Unit 42 discovered four trojanized applications disguised as two-factor authentication (2FA) tools and an AI image upscaler on the Microsoft Store. The malicious..."
date: 2026-12-02T06:14:58+05:30
tags: [MicrosoftStore, Malware, Unit42, Cybersecurity, Trojan]
categories: ["AI", "Cybersecurity", "Malware Analysis", "Windows Security", "App Distribution"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/01/windows.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Unit 42 Finds Trojanized Apps on Microsoft Store

Researchers at Palo Alto Networks Unit 42 discovered four trojanized applications disguised as two-factor authentication (2FA) tools and an AI image upscaler on the Microsoft Store. The malicious apps, which had hundreds of downloads between September and November, were identified as bypassing sandboxing and deploying persistent Trojans before being removed from the store at Microsoft's request.

## 🔍 Overview

The campaign involved four specific apps distributed through the Microsoft Store, identified by Unit 42 in a detailed report:

- **2FA Code Engine**: An authenticator that provides local 2FA.
- **Ascalora**: A local AI image upscaler for Windows.
- **Velora Auth**: An authenticator that provides local 2FA.
- **Vespera Auth**: An authenticator that provides local 2FA.

The main distribution channel was malvertising and SEO poisoning that ranked high for malicious Microsoft Store URL results when searching for an ‘authenticator.’

## 🧩 How it works

The malicious campaign ran in two waves. The first wave featured the Win32-based **2FA Code Engine**. After its removal, the second wave introduced MSIX-packaged Electron-based apps: **Ascalora**, **Velora Auth**, and **Vespera Auth**. These second-wave apps performed their advertised functions while running malicious code in the background.

Key technical details include:

- **Sandbox Bypass**: The apps used the `runFullTrust` capability to run outside the Windows AppContainer sandbox.
- **Payload Hiding**: Malicious code was tucked inside the Electron app’s `resources\app.asar` archive, within an 182MB Electron wrapper intended to hinder automated analysis.
- **C2 Communication**: The apps fingerprinted the computer and used Telegram XOR markers to discover command-and-control (C2) servers. In the second-wave authenticator apps, generating a 2FA code could trigger a check-in with the C2.
- **Antivirus Evasion**: The malware withheld further actions when it detected third-party antivirus. On systems protected by Microsoft Defender, it requested administrator privileges through a UAC prompt and attempted to exclude the C: drive from scanning.
- **Persistence**: A PowerShell script fetched additional payloads from GitHub or attacker-controlled servers. The malware used scheduled tasks and Windows Registry entries to make backdoors appear as "Boost Note" or "GitHub Desktop" running across logins.

## ⚙️ Key details

- Three of the malicious apps used Microsoft-signed installers.
- The 2FA Code Engine app relied on an installer signed by FILIP KOZJAK and Caphyon SRL.
- Unit 42 observed a backup implant posing as "Fileside."
- The backdoors were capable of executing commands and running additional files.

## 💡 Why it matters

Users of any of the three authenticator apps should treat any accounts they enrolled there as potentially compromised. Recommended actions include rotating credentials and re-enrolling multi-factor authentication (MFA) using a trusted authenticator.

![figure](https://www.bleepstatic.com/images/news/u/1220909/2026/December/apps.jpg)

#MicrosoftStore #Malware #Unit42 #Cybersecurity #Trojan

---

*Source: [Fake 2FA and AI apps on Microsoft Store hide backdoors](https://www.bleepingcomputer.com/news/security/fake-2fa-and-ai-apps-on-microsoft-store-hide-backdoors/)*
