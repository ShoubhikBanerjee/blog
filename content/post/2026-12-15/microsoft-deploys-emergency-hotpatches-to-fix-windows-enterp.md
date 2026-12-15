---
title: "Microsoft Deploys Emergency Hotpatches to Fix Windows Enterprise Startup Failures"
slug: "microsoft-deploys-emergency-hotpatches-to-fix-windows-enterprise-startup-failures"
description: "Microsoft is rolling out out-of-band emergency hotpatch updates to resolve Windows startup failures affecting a limited number of enterprise devices that received December 2026 hotpatch updates..."
date: 2026-12-15T18:07:40+05:30
tags: [Microsoft, Windows, Hotpatch, Enterprise, SecurityPatching]
categories: ["AI", "Operating Systems", "Security Patching", "Enterprise IT", "Windows"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/09/Windows-headpic.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Microsoft Deploys Emergency Hotpatches to Fix Windows Enterprise Startup Failures

Microsoft is rolling out out-of-band emergency hotpatch updates to resolve Windows startup failures affecting a limited number of enterprise devices that received December 2026 hotpatch updates (KB5135659, KB5143587, or KB5143900). The known issue is confined to enterprise systems enrolled in hotpatching and running Windows Server 2025 or Windows 11 24H2 and later.

## 🔍 Overview

After installing the December 2026 Windows hotpatch update, a limited number of enterprise devices failed to start and displayed error 0xC0000428. The failure occurs when a device restarts and Windows cannot verify the signatures of certain hotpatched drivers that load during startup. The issue has been observed only on a limited number of enterprise devices within Microsoft's own environment, with no reports of the problem outside that environment.

## ⚙️ Key details

Microsoft is now installing the following out-of-band hotpatches automatically on hotpatch-enrolled enterprise devices to address the startup problems:

| Product | Hotpatch ID |
|---|---|
| Windows 11, versions 26H2, 25H2, and 24H2 | KB5144098 |
| Windows Server 2025 | KB5143994 |

## 🧩 How hotpatching works

When hotpatching is enabled, Windows deploys security updates by patching the in-memory code of running processes without restarting them or rebooting the systems. This is the mechanism that, in this case, introduced drivers whose signatures could not be verified after a restart, leading to the startup failure.

## 📅 Recent related issues

- In early December, Microsoft resolved a separate known issue that caused boot problems on systems with outdated PxHlpa64.sys drivers after installing Windows 11 updates released since October 2026.
- Last month, Microsoft pushed another set of emergency hotpatches to fix Windows Server 2025 crashes triggered by the November 2026 security hotpatch update (KB5131077), one week after confirming that the same update was behind installation and launch issues affecting Office and third-party applications.

## 🚀 Availability timeline

- **February 2022:** Hotpatching reached general availability for Windows Server 2022 Datacenter: Azure Edition.
- **September 2024:** Microsoft began testing hotpatches in public preview for Windows Server 2025.
- **November 2024:** Public preview testing extended to Windows 11 24H2 and Windows 365.
- **April 2025:** Hotpatch updates became available for business customers on Windows 11 Enterprise 24H2 (x64 AMD/Intel systems).

#Microsoft #Windows #Hotpatch #Enterprise #SecurityPatching

---

*Source: [Microsoft pushes emergency hotpatch for Windows startup issues](https://www.bleepingcomputer.com/news/microsoft/microsoft-releases-out-of-band-hotpatch-to-fix-windows-startup-issues/)*
