---
title: "Microsoft Fixes SQL Server Connection Leak in December 2026 Updates"
slug: "microsoft-fixes-sql-server-connection-leak-in-december-2026-updates"
description: "Microsoft has released a fix for a known issue that caused SQL Server performance and stability problems after installing Windows updates from October 2026."
date: 2026-12-09T22:09:01+05:30
tags: [Microsoft, SQLServer, WindowsUpdates, ITSecurity]
categories: ["AI", "Enterprise IT", "Database Management", "Security Updates", "Windows"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/09/Windows-headpic.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Microsoft Fixes SQL Server Connection Leak in December 2026 Updates

Microsoft has released a fix for a known issue that caused SQL Server performance and stability problems after installing Windows updates from October 2026.

## 🔍 Overview
The issue was previously acknowledged by Microsoft, where server queries would leave connections open after completion, leading to degraded server performance over time. The problem affected both server systems (Windows Server 2012 and later) and client systems (Windows 10 and Windows 11).

## 🧩 How it works
The specific failure occurs with SQL Server linked server queries that use OLE DB providers to connect to external databases, including Oracle and PostgreSQL. In affected environments, administrators observed an increasing number of open connections to external databases even when the associated queries were no longer running.

## ⚙️ Key details
Microsoft confirmed on Tuesday that the issue is resolved by installing the December 2026 cumulative updates. The specific Knowledge Base articles addressing the fix are:

| Operating System | Update ID |
| :--- | :--- |
| Windows 11 | KB5135566 |
| Windows Server 2025 | KB5134635 |
| Windows Server 2022 | KB5133464 |

For administrators who cannot immediately deploy these updates, Microsoft shared a temporary workaround requiring a restart of the SQL service. However, this workaround may kill active queries and the issue may resurface after some time.

## 💡 Why it matters
This update addresses an issue where SQL Server linked server connections might remain open after queries complete, which could cause connections to accumulate and degrade server performance over time.

#Microsoft #SQLServer #WindowsUpdates #ITSecurity

---

*Source: [Microsoft resolves SQL Server issues caused by Windows updates](https://www.bleepingcomputer.com/news/microsoft/microsoft-resolves-sql-server-issues-caused-by-windows-updates/)*
