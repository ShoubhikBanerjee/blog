---
title: "Microsoft warns TPM 2.0 absence can cause Windows 11 performance issues after November 2026 update"
slug: "microsoft-warns-tpm-2-0-absence-can-cause-windows-11-performance-issues-after-november-2026-update"
description: "Microsoft has issued a service alert indicating that Windows 11 devices lacking a TPM 2.0 chip may suffer performance problems after the November 2026 security updates."
date: 2026-12-15T22:12:05+05:30
tags: [Microsoft, TPM, Windows11, SecurityUpdates]
categories: ["AI", "Operating Systems", "Security", "System Administration"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/14/Windows11.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Microsoft warns TPM 2.0 absence can cause Windows 11 performance issues after November 2026 update

Microsoft has issued a service alert indicating that Windows 11 devices lacking a TPM 2.0 chip may suffer performance problems after the November 2026 security updates.

## 🔍 Overview
- TPM 2.0 is a dedicated processor that provides hardware‑based security functions and stores encryption keys and security credentials.
- Microsoft announced TPM 2.0 as a mandatory requirement for Windows 11 in June 2021, calling it “a non‑negotiable standard for the future of Windows.”
- The requirement was reiterated two years ago after users created tools to bypass it.

## ⚙️ Issue Details
- Microsoft warned on Monday that systems without a TPM 2.0 may experience performance issues and freezes after installing the November 2026 security updates.
- In virtual desktop infrastructure (VDI) environments, devices without TPM show high CPU usage, startup or sign‑in delays, and apps or input that stop responding.
- Task Manager may show high CPU usage by `svchost.exe`.
- Event Viewer may report repeated `KeyPreGenTask` failures with error codes `0x80090010` or `0x80090030`.
- The issue also appears on devices with certain third‑party virtual TPM (vTPM) configurations.

### Error Codes
| Error Code | Occurs When |
|------------|-------------|
| 0x80090010 | KeyPreGenTask failure |
| 0x80090030 | KeyPreGenTask failure |
| 0x800f081f | KB5135566 cumulative update fails to install |

## 🛠️ Workarounds
- Enable TPM 2.0 on affected devices (temporary fix).
- Use Known Issue Rollback (KIR) to revert problematic updates:
  - Install and configure the appropriate Group Policy and set it to **Disabled**.
  - Restart the device after changing the policy.
  - If a Hotpatch update is present, uninstall it and install the corresponding standard cumulative update before KIR can apply.
- Microsoft notes that the Group Policy disables the change causing the issue while customers restore a supported TPM configuration.

## 📅 Timeline
- **June 2021** – TPM 2.0 announced as mandatory for Windows 11.
- **Two years ago** – Microsoft reiterated TPM as a non‑negotiable standard after bypass tools emerged.
- **November 2026** – Security updates cause freezes on TPM‑less systems.
- **December 2026** – Microsoft confirmed investigation into update failures (KB5135566) and earlier November update failures on systems with the October preview update.

![figure](https://www.bleepingcomputer.com/www.bleepstatic.com/c/t/ztw27-sb.jpg)

#Microsoft #TPM #Windows11 #SecurityUpdates

---

*Source: [Microsoft warns of freezes, performance issues on PCs without TPM](https://www.bleepingcomputer.com/news/microsoft/microsoft-warns-of-performance-issues-after-november-windows-updates/)*
