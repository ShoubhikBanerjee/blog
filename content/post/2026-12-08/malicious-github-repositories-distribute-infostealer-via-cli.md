---
title: "Malicious GitHub repositories distribute infostealer via ClickFix attacks"
slug: "malicious-github-repositories-distribute-infostealer-via-clickfix-attacks"
description: "Threat actors are flooding GitHub with hundreds of fake repositories impersonating popular Windows applications to distribute information-stealing malware through ClickFix attacks. The campaign uses..."
date: 2026-12-08T12:11:16+05:30
tags: [GitHub, ClickFix, InfoStealer, PowerShell, Malware, Security]
categories: ["AI", "Cybersecurity", "Malware Analysis", "Threat Intelligence", "Cloud Security"]
image: "https://www.bleepstatic.com/content/hl-images/2022/09/03/data-theft.jpeg"
author: "Shoubhik Banerjee"
draft: false
---

# Malicious GitHub repositories distribute infostealer via ClickFix attacks

Threat actors are flooding GitHub with hundreds of fake repositories impersonating popular Windows applications to distribute information-stealing malware through ClickFix attacks. The campaign uses malicious GitHub repositories with artificially inflated star counts to promote fraudulent software download sites hosted on GitHub Pages, tricking visitors into executing malicious PowerShell commands.

## 🧩 How it works
The attack flow begins with threat actors creating fake repositories that impersonate well-known software. These repositories contain no actual software code but feature artificially high star counts to appear legitimate. When users click the "Download" button, they are redirected to a GitHub Pages site at `github.io` rather than an installer. This site prompts users to run a PowerShell command that downloads and executes a script hosted on `file-installer[.]cc` or `windows-installer[.]pro`.

The server uses user-agent detection: if accessed with a Chrome user agent, it returns a harmless script that displays a fake "Windows component check" message stating no issues were found. However, if accessed with a Windows PowerShell user agent, the server returns a malicious script that downloads a Base64-encoded Windows executable, decodes it, saves it as `cmmd.exe`, and launches the malware. If running with administrative privileges, the script attempts to disable Windows SmartScreen and configure Microsoft Defender to exclude the entire C: drive from scans. It also captures a screenshot of the victim's desktop and uploads it to the attacker's server before displaying a fake diagnostic scan.

## 📊 Key details
BleepingComputer examined two malicious repositories impersonating ASUS Armoury Crate and OpenVPN Connect, both of which had accumulated over 300 stars despite having no forks or watchers. The malware is detected as information-stealing malware by VirusTotal and communicates with a command-and-control server hosting a Russian-language panel named "Nox." In October, VirusTotal researchers reported on an infostealer called NOX Stealer, later rebranded as BOMBAY Stealer.

## ⚙️ Campaign scale
A researcher named Armel reported that threat actors created 214 GitHub accounts in just 39 minutes on November 22. Two days later, these accounts published 215 repositories impersonating Windows applications. While GitHub took down 213 of these repositories within four days, the remaining two were confirmed as violations on December 1. However, the campaign remains active; another 270 GitHub accounts were created across two batches on November 27 and November 28, with 267 of their repositories still online at the time of the researcher's findings.

The repositories impersonate a wide range of software and security products:

| Impersonated Application | Type |
|--------------------------|------|
| ChatGPT | Popular Software |
| Zoom | Popular Software |
| WhatsApp Business | Popular Software |
| Adobe Premiere Pro | Popular Software |
| AutoCAD | Popular Software |
| GitHub Desktop | Popular Software |
| Docker Desktop | Popular Software |
| VMware Workstation | Popular Software |
| Epic Games Launcher | Popular Software |
| Bitdefender | Security Product |
| Avast | Security Product |
| Kaspersky | Security Product |
| Proton VPN | Security Product |
| Bitwarden | Security Product |
| LastPass | Security Product |

## 💡 Why it matters
Anyone who has executed these commands should assume their device may be compromised. Recommended actions include running a full malware scan, resetting all passwords from a clean device, and revoking active login sessions.

![figure](https://www.bleepstatic.com/images/news/security/c/clickfix/github-software-downloads/fake-asus-armoury-repo.jpg)

#GitHub #ClickFix #InfoStealer #PowerShell #Malware #Security

---

*Source: [Hackers flood GitHub with fake Windows apps to spread infostealers](https://www.bleepingcomputer.com/news/security/hackers-flood-github-with-fake-windows-apps-in-clickfix-attacks/)*
