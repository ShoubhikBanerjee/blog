---
title: "Huntress Tracks Evolving ClickFix Attacks and Large-Scale Device Code Phishing Campaign"
slug: "huntress-tracks-evolving-clickfix-attacks-and-large-scale-device-code-phishing-campaign"
description: "Security researchers at Huntress have been tracking two significant AI-assisted threat campaigns this year: the evolving ClickFix social engineering attack chain and a large-scale device code..."
date: 2026-12-03T22:10:54+05:30
tags: [Cybersecurity, ThreatIntelligence, SocialEngineering, CloudSecurity, Microsoft365]
categories: ["AI", "Cybersecurity", "Threat Intelligence", "Cloud Security", "Identity Management"]
image: "https://www.bleepstatic.com/content/posts/2026/11/27/20261125_Bleeping-Computer-Article.png"
author: "Shoubhik Banerjee"
draft: false
---

# Huntress Tracks Evolving ClickFix Attacks and Large-Scale Device Code Phishing Campaign

Security researchers at Huntress have been tracking two significant AI-assisted threat campaigns this year: the evolving ClickFix social engineering attack chain and a large-scale device code phishing operation targeting Microsoft Entra ID environments.

## 🔍 ClickFix Attack Evolution

ClickFix is most commonly known for tricking people into running a command that downloads a malicious script, loader, or infostealer. Huntress researchers have been tracking how these attacks go further, using it as the first step of intrusions that spread across a network.

Several recent campaigns used malvertising to send people to ClickFix pages. In one instance, a user searched Bing for Westlaw, a legal research service for lawyers, and clicked a paid ad. After a couple of redirects, including a typosquatted domain, they landed on a fake Westlaw site with the ClickFix instructions. In another campaign, searches for LinkedIn or real estate led to the threat actor's site, including a spoofed LinkedIn page.

## 🧩 How ClickFix Works

Huntress security researcher John Hammond discovered a compromised dental practice site whose Manage Consent pop-up was part of the lure: clicking Accept, or anywhere on the page, brought up a fake Cloudflare "Verify that you are human" check. A fake CAPTCHA tells a user to press two keys and paste a command. They do, Windows runs it as designed, and a password stealer and remote access tool land on the machine.

After the box is checked, a PowerShell command is copied to the clipboard. We've recently seen attackers add colored terminal messages so it looks like a verification is underway while the payload downloads and runs. The dental site went furthest—its pasted PowerShell command created a full Cloudflare Security Challenge window, with progress bars that turned green as each fake check finished.

## ⚙️ Key Details

| Technique | Description |
|-----------|-------------|
| Malvertising | ClickFix campaigns delivered through ads in search results for Westlaw, LinkedIn, and real estate |
| Typosquatting | Redirects include typosquatted domains leading to fake service sites |
| Steganography | Attackers hid malicious programs inside image files (PNG) carrying full executables in their pixel data |
| DuskDesk RAT | Malware disguised as IT software; an MSI package installed this Node.js-based RAT echoing RustDesk |
| Browser cache planting | On the dental site, attackers planted a file before the command ran, saving it to browser cache for the command to find and execute |

ClickFix has grown beyond dropping a single script or loader. It was high severity in Huntress EDR nearly 99% of the time this year.

In an early September incident, an attacker used ClickFix to get from one infected computer to a domain controller, the server that manages accounts and access across a Windows network. The attacker mapped Active Directory with built-in Windows tools, opened a reverse SSH tunnel to attacker-controlled infrastructure, and used Windows Remote Management (WinRM) to reach the primary domain controller. There, they created a new user account and tried to add it to the local administrators group.

Earlier cases spread through networks too: a February incident reached a Windows server and two domain controllers, and a May incident reached 11 hosts before it was stopped.

In two incidents, a ClickFix campaign delivered malware disguised as IT software. An MSI package installed DuskDesk, a Node.js-based RAT whose name echoes RustDesk, a legitimate remote monitoring and management tool. A Run key, a Windows setting that starts a program at every logon, kept it running after restarts, and the infected computer connected to a remote IP address, potentially giving the attacker a way to control it.

In another incident, attackers hid malicious programs inside image files, a technique called steganography, to get past network monitoring and file-based security controls. While a fake Cloudflare verification ran in a terminal window, the pasted command unpacked a ZIP file, and a script from it downloaded PNG images carrying full executables in their pixel data. The script rebuilt the programs on disk and ran them, then set up a scheduled task and Run key so the malware kept running and the attacker kept remote access.

On the dental site, attackers planted a file on the visitor's computer before the pasted command ever ran. When the page loaded, it saved a 17,635-byte file into the browser's cache, where browsers store copies of web content. The ClickFix command, which varied by browser, then searched that cache for a file of exactly that size, copied it to the Temp folder as a batch file, and ran it, launching several second-stage payloads.

## 🔐 Device Code Phishing Campaign

Hackers in an ongoing device code phishing campaign registered more than 400 rogue Windows devices in Microsoft Entra ID environments across 305 organizations. The operation started in November, and the attacker registered the devices to 326 Entra ID identities, allowing them to maintain access even after password resets.

Researchers at managed detection and response company Huntress are tracking the campaign and say that the threat actor's objective appears to be data theft from company resources, including OneDrive, SharePoint, and Exchange.

Huntress says that "throughout November 2026, we observed 468 registrations across 326 identities in 305 organizations." During the workdays of the first two weeks of the month, the attacker registered 276 devices (Windows build 10.0.19041.928) at 168 organizations, using a recognizable naming pattern: "MH-" followed by 16 uppercase hex characters.

The attacks begin with victims being tricked into entering an attacker-generated device sign-in code on Microsoft's legitimate authentication page and completing the sign-in. This allows the attacker to obtain valid access and refresh tokens, which are used to register a rogue device in the victim's Microsoft Entra ID environment and obtain a Primary Refresh Token (PRT). In doing so, the threat actor enables persistent access to the victim's organization's resources through single sign-on.

This is a typical device code phishing attack chain, which has become a common attack method targeting Microsoft 365 accounts, with multiple phishing-as-a-service (PhaaS) operations adopting it (e.g., Tycoon2FA, Greatness, and Kali365). In one recent campaign uncovered by Push Security, attackers used the Kali365 PhaaS and fake OpenAI and SpaceX event invitations to trick victims into authorizing access to their work accounts.

In the observed attacks, Huntress observed sign-ins to Microsoft Entra ID (formerly Azure Active Directory) and Microsoft Office, in many cases followed by access to OneDrive, SharePoint, or Exchange.

Huntress has found that all device registrations reported a Windows build that is the default in the ROADtools open-source security toolkit for Microsoft Entra ID. The tool is used to inspect an organization's Entra environment and test how Microsoft handles sign-ins, tokens, and device registration, but in these attacks, Huntress suspects it was abused to register rogue devices.

The researchers observed 46 device names across all attacks, with some used in up to 24 unrelated organizations and remaining in use for up to 10 days.

## 🛡️ Recommended Actions

Huntress recommends that impacted organizations delete the rogue devices from Entra ID, revoke the user's sessions, and reset their credentials. If the rogue devices aren't removed, the attacker's Primary Refresh Token can survive a password reset, so device removal should be the first remediation step.

Users should enter device codes only when they started the sign-in process themselves or know that it was initiated by a trusted party. Microsoft recommends blocking device-code authentication through Entra Conditional Access wherever it isn't needed.

![Fake Cloudflare CAPTCHA](https://www.bleepstatic.com/images/news/security/h/huntress-labs/clickfix-attack-chains/fake-cloudflare-captcha.jpg)

![Device Registrations Map](https://www.bleepstatic.com/images/news/u/1220909/2026/December/deviceregs.jpg)

![figure](https://www.bleepstatic.com/images/news/security/h/huntress-labs/clickfix-attack-chains/fake-cloudflare-captcha.jpg)

![figure](https://www.bleepstatic.com/images/news/u/1220909/2026/December/deviceregs.jpg)

#Cybersecurity #ThreatIntelligence #SocialEngineering #CloudSecurity #Microsoft365

---

*Source: [How Attackers Are Adapting ClickFix Into Longer Attack Chains](https://www.bleepingcomputer.com/news/security/how-attackers-are-adapting-clickfix-into-longer-attack-chains/)*
*Source: [Device-code phishing campaign plants rogue devices in 305 Entra tenants](https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/)*
