---
title: "Technical analysis of the Rust-based RandReaper data wiper"
slug: "technical-analysis-of-the-rust-based-randreaper-data-wiper"
description: "A Rust-based UEFI wiper known as 'RandReaper' was deployed in a destructive attack against an Israeli company. While ESET previously disclosed this March 2026 attack, the firm has now released a..."
date: 2026-12-17T06:12:31+05:30
tags: [Cybersecurity, Malware, UEFI, ESET, DataWiper]
categories: ["AI", "Cybersecurity", "Threat Intelligence", "Malware Analysis"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/16/malicious-checkdsk.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Technical analysis of the Rust-based RandReaper data wiper

A Rust-based UEFI wiper known as 'RandReaper' was deployed in a destructive attack against an Israeli company. While ESET previously disclosed this March 2026 attack, the firm has now released a detailed technical analysis of the malware's operations.

## 🔍 Overview
RandReaper is designed to erase data on fixed and removable drives while attempting to disguise its activity as a legitimate Windows CHKDSK process. The malware changes the desktop wallpaper to a message in Hebrew that states: "We do not intend to kill you. Entry to the place is forbidden until further notice."

## 🧩 How it works
The malware consists of two primary components:

| Component | File Name | Purpose |
| :--- | :--- | :--- |
| Installer | Outlook_Installer.exe | Windows-based deployment tool |
| UEFI Application | uefi_eraser.efi | Destructive wiping logic |

Depending on the target firmware, the malware employs different tactics:

*   **BIOS systems:** Erases the primary disk and replaces the master boot record (MBR) with code that displays a notification after reboot.
*   **UEFI systems:** Attempts to replace legitimate bootloaders so the wiper executes before Windows starts.
*   **Data destruction:** The UEFI component uses the processor's RDRAND instruction to overwrite storage; if the processor lacks this instruction, the wiper does not function.

## ⚙️ Key details
ESET observed several operational issues during the attack:

*   **Deployment failures:** Coding errors in the installer prevented it from finding the EFI System Partition, leading attackers to manually place copies of the wiper in various locations.
*   **Execution barriers:** The malware is unsigned, meaning UEFI Secure Boot prevents its execution. ESET found no evidence of attackers bypassing this security feature.

## 💡 Prevention and mitigation
To defend against these attacks, ESET recommends the following measures:

*   Enable Secure Boot.
*   Install firmware updates.
*   Retire unsupported hardware.
*   Monitor for unauthorized changes to the boot chain and the EFI System Partition.

![figure](https://www.bleepstatic.com/images/news/security/r/randreaper/wiper-message.jpg)

#Cybersecurity #Malware #UEFI #ESET #DataWiper

---

*Source: [RandReaper UEFI data wiper poses as Windows CHKDSK while erasing drives](https://www.bleepingcomputer.com/news/security/randreaper-uefi-data-wiper-poses-as-windows-chkdsk-while-erasing-drives/)*
