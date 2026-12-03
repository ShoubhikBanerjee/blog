---
title: "Microsoft Confirms Windows 11 Updates Cause Boot Issues on Outdated Drivers"
slug: "microsoft-confirms-windows-11-updates-cause-boot-issues-on-outdated-drivers"
description: "Microsoft has confirmed that Windows 11 updates released since October 2026 are causing system startup and boot issues on devices running outdated versions of the PxHlpa64.sys driver. This driver is..."
date: 2026-12-03T22:10:54+05:30
tags: [Windows11, Microsoft, TechSupport, WindowsUpdate, Cybersecurity]
categories: ["AI", "Operating Systems", "Software Updates", "Tech News"]
image: "https://www.bleepstatic.com/content/hl-images/2026/11/12/Windows-11-headpic.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Microsoft Confirms Windows 11 Updates Cause Boot Issues on Outdated Drivers

Microsoft has confirmed that Windows 11 updates released since October 2026 are causing system startup and boot issues on devices running outdated versions of the PxHlpa64.sys driver. This driver is installed by various media, disc-burning, and older Adobe software to manage CD and DVD burning functionality.

## 🔍 Overview
- **Affected Updates**: Windows 11 updates released on or after October 28, 2026.
- **Symptoms**: Affected devices may experience startup failures, freeze or stop responding at the Windows logo, restart repeatedly, or boot into Automatic Repair or the Windows recovery screen.
- **Root Cause**: The issue occurs on systems with version 3.1.16 or earlier of the `PxHlpa64.sys` driver when Virtualization-Based Security (VBS) is enabled.

## 🧩 How it works
When virtualization-based security (VBS) is enabled on Windows 11 version 24H2 and later, Windows cannot load the affected driver during startup. VBS powers several key security features in Windows, including:
- Hypervisor-Protected Code Integrity (HVCI / Memory Integrity)
- Windows Defender Credential Guard
- Kernel Data Protection (KDP)
- Hypervisor-Enforced Paging Translation (HVPT)

## ⚙️ Affected Software
The legacy filter driver is commonly installed by the following programs, even on devices that do not have a physical DVD drive:
- Adobe Photoshop Elements 9 or older versions
- Adobe Premiere Elements (older versions)
- Roxio Creator and older Roxio disc-burning software
- Corel WinDVD and older Corel or Sonic disc-burning software

## 🛠️ Mitigation and Resolution
Microsoft recommends several pathways to resolve or prevent the issue depending on whether your device can currently boot:

- **For functioning systems**:
  1. Navigate to `C:\Windows\System32\drivers`, right-click the `PxHlpa64.sys` file, and check the Properties/Details tab to verify the version.
  2. If the version is 3.1.16 or earlier, update the associated software to obtain a compatible version (driver version 3.1.17 and later are not affected).
  3. If the associated software is no longer needed, uninstall it via **Settings > Apps > Installed apps** and restart the device.
  4. After updating or removing the driver, check for updates via **Settings > Windows Update**.

- **For systems that cannot start**:
  1. Use the Windows Recovery Environment (WinRE) to rename the driver so that the operating system does not attempt to load it at startup.
  2. Once Windows starts successfully, update or uninstall the associated software.

#Windows11 #Microsoft #TechSupport #WindowsUpdate #Cybersecurity

---

*Source: [Microsoft: Recent Windows updates cause boot issues on some PCs](https://www.bleepingcomputer.com/news/microsoft/microsoft-recent-windows-updates-cause-boot-issues-on-some-pcs/)*
