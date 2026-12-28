---
title: "Microsoft Teams custom file blocking reaches general availability"
slug: "microsoft-teams-custom-file-blocking-reaches-general-availability"
description: "Microsoft has made a new capability generally available in Teams that allows administrators to customize the list of file extensions blocked by Weaponizable File Protection. This update provides..."
date: 2026-12-28T22:12:55+05:30
tags: [MicrosoftTeams, CISecurity, M365, Cybersecurity]
categories: ["AI", "Cloud Security", "Product Updates", "Enterprise IT", "Microsoft 365"]
image: "https://www.bleepstatic.com/content/hl-images/2026/10/23/Microsoft-Teams-phishing.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Microsoft Teams custom file blocking reaches general availability

Microsoft has made a new capability generally available in Teams that allows administrators to customize the list of file extensions blocked by Weaponizable File Protection. This update provides organizations with greater control over their security posture to better meet specific security requirements.

## 🔍 Overview
Weaponizable File Protection is a messaging safety feature that blocks chat or channel messages containing dangerous file attachments. The new feature allows administrators to modify the default list of commonly associated file extensions to align with their organization's needs. This feature was announced in September and began rolling out in November 2026 before reaching general availability this month.

## 🧩 How it works
Administrators can customize the block list using two primary methods:
*   **Teams Admin Center:** Navigate to Messaging > Messaging settings, turn the "Weaponizable file protection" toggle On, and add or remove extensions in the "Add extensions" pane.
*   **PowerShell:** Use the `Set-CsTeamsMessagingConfiguration` cmdlet to create a custom list of blocked file types.

It is important to note that organizations using a custom blocking list will no longer receive automatic updates to the Microsoft-recommended default list. However, admins can reset the configuration to the default list and resume automatic updates at any time via the "Reset to default" option.

## 🚀 Availability
This feature is available across all standard multi-tenant cloud environments worldwide on the following platforms:
*   Android
*   Desktop
*   iOS
*   macOS
*   Web

## 💡 Why it matters
This update is part of a broader series of Teams security improvements designed to protect organizations from evolving threats. Recent enhancements include:
*   Blurring QR codes sent by external senders to reduce phishing and fraud risks.
*   Allowing users to report suspicious guest invitations to help security teams identify and block attacks.
*   A new meeting protection policy that automatically blocks identified external bots and allows admins to block external users via the Defender portal to thwart social engineering attacks by cybercrime groups.
*   AI-powered voice phishing detection that analyzes one-to-one calls with external users for signs of social engineering and scams.

![figure](https://www.bleepstatic.com/images/news/u/1109292/2026/weaponizable-file-protection.png)

#MicrosoftTeams #CISecurity #M365 #Cybersecurity

---

*Source: [Microsoft Teams now lets admins block custom file extensions](https://www.bleepingcomputer.com/news/microsoft/microsoft-teams-now-lets-admins-block-custom-file-extensions/)*
