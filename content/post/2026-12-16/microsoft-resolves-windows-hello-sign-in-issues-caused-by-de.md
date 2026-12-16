---
title: "Microsoft resolves Windows Hello sign-in issues caused by December 2026 updates"
slug: "microsoft-resolves-windows-hello-sign-in-issues-caused-by-december-2026-updates"
description: "Microsoft has resolved a known issue that caused Windows Hello sign-in problems following the installation of the December 2026 Windows security updates. The issue affected Windows 11 Intune-managed..."
date: 2026-12-16T22:11:09+05:30
tags: [Windows, Microsoft, Cybersecurity, SystemUpdates, WindowsHello]
categories: ["AI", "Operating Systems", "Information Security", "Software Updates", "Authentication"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/16/Microsoft.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Microsoft resolves Windows Hello sign-in issues caused by December 2026 updates

Microsoft has resolved a known issue that caused Windows Hello sign-in problems following the installation of the December 2026 Windows security updates. The issue affected Windows 11 Intune-managed devices with the EnableESSwithSupportedPeripherals policy enabled.

## 🔍 Overview

The sign-in issues were attributed to a recent update to Windows Enhanced Sign-in Security (ESS) requirements. This update triggered authentication problems with some biometric devices, preventing users from signing in using facial recognition, fingerprint, or a PIN code. The problem was specific to users on Microsoft Intune-managed devices running Windows 11 with the latest Windows Security update KB5135566.

## ⚙️ Key details

- **Affected Systems:** Windows 11 Intune-managed devices.
- **Specific Update:** KB5135566.
- **Trigger Policy:** EnableESSwithSupportedPeripherals.
- **Symptoms:** Facial recognition, fingerprint, and PIN code sign-in failures.
- **Resolution Method:** Known Issue Rollback (KIR).

## 🚀 Availability

On Friday, Microsoft confirmed that a fix is available for affected customers through Known Issue Rollback (KIR), a Windows feature that helps reverse buggy updates pushed via Windows Update. IT administrators can find further information on deploying and configuring KIR group policies on Microsoft's support website. Further details regarding how to access and deploy the KIR are available in WI1588583 within the Windows release health page.

## 💡 Why it matters

Microsoft stated it is reviewing its update procedures to understand why the impact to sign-in functionality was not caught during the testing phase. This incident follows a similar issue in April 2025, which broke Windows Hello on systems using the Kerberos PKINIT security protocol if Credential Guard was enabled. Additionally, December 2026 security update failures have been linked to Windows updates released since October, leading to the rollout of emergency hotpatch updates to address Windows startup failures on enterprise systems and an emergency fix for Windows Bluetooth issues.

#Windows #Microsoft #Cybersecurity #SystemUpdates #WindowsHello

---

*Source: [Microsoft fixes Windows Hello issues caused by December updates](https://www.bleepingcomputer.com/news/microsoft/microsoft-fixes-windows-hello-issues-caused-by-december-updates/)*
