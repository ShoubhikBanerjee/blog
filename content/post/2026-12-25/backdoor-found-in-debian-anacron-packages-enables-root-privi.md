---
title: "Backdoor Found in Debian Anacron Packages Enables Root Privilege Escalation"
slug: "backdoor-found-in-debian-anacron-packages-enables-root-privilege-escalation"
description: "A backdoor was discovered in Debian’s Anacron packages that could let attackers with limited Linux access elevate to root."
date: 2026-12-25T22:06:45+05:30
tags: [LinuxSecurity, PrivilegeEscalation, Debian]
categories: ["AI", "Cybersecurity", "Linux"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/25/malicious-linux.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Backdoor Found in Debian Anacron Packages Enables Root Privilege Escalation

A backdoor was discovered in Debian’s Anacron packages that could let attackers with limited Linux access elevate to root.

## 🔍 Overview
- Google security researcher Charlie Schaezlein discovered the backdoor during an audit of Debian packages.
- The backdoor is tracked as CVE-2026-159651.
- Affected Anacron versions: 2.3-46 through 2.3-53, distributed through Debian’s unstable, testing, and experimental branches.
- Debian 13 (Trixie) ships with version 2.3-43, which is unaffected.
- The backdoored package also shipped with Ubuntu 26.10 and Kali Linux (patched on December 25).

## 🧩 How it works
- The backdoor checks for a 4 KB file in the Linux /tmp directory named "/tmp/anacron-XXXXXXX", where XXXXXXX is derived from the system time.
- It retrieves a Base64‑encoded string from an error message in Anacron’s source code and decodes it to obtain a SHA256 hash and the path "/usr/sbin/anacron":
  `d7f2db3b224f3a5fe4365534d3c64bbf893f5329beabd698d3c65fb93964d01d`.
- The backdoor calculates the SHA256 hash of the file and compares it to the extracted hash.
- If the hashes match, Anacron’s email notification feature is used to execute the file’s contents as a command with root privileges.
- The /tmp directory is usually accessible to unprivileged users, enabling threat actors who already have low‑level access to a Linux system to use the backdoor for privilege escalation.

## ⚙️ Key Details
- The malicious code was introduced by a person named "Henri P" through a commit that claimed to fix a bug report submitted by the same person.
- Commit description: "Adds option to generate hash of job scripts for anacron to check before running jobs. Updates logging options for more helpful error messages and easier debugging."
- According to Debian’s package changelog, the code changes were added in Anacron version 2.3-46 on December 18, 2025.
- The backdoor was concealed across different parts of Anacron’s source code, including functions used to parse configuration files, verify file hashes, execute scheduled jobs, and send email notifications.
- Google confirmed the backdoor’s functionality by modifying a vulnerable Anacron binary to accept a test payload and successfully executed a command with root privileges during testing.
- Google privately disclosed its findings to the Debian Security Team on December 23, 2026.
- The following day, Debian Security Team member Sébastien Delafond removed the backdoor in Anacron version 2.3-53.1, reverting the malicious commit introduced a year earlier.
- Users running affected versions of Anacron should upgrade to a package containing the fix and check their systems for signs of compromise.
- It is currently unclear whether the backdoor was ever used in attacks or if any downstream Linux distributions incorporated the affected packages.

## 📦 Availability
| Distribution | Affected Versions | Notes |
|--------------|-------------------|-------|
| Debian | 2.3-46 through 2.3-53 | shipped in unstable, testing, experimental branches |
| Ubuntu | 26.10 | stable release |
| Kali | 2.3-46 through 2.3-53 | patched on December 25 |

## 📌 Takeaway
- Upgrade Anacron to a fixed package.
- Verify that no /tmp/anacron‑* files exist.
- Monitor for unexpected root‑privileged command execution.

![Anacron backdoor] (https://www.bleepstatic.com/images/news/security/l/linux/anacron-backdoor/anacron-backdoor.jpg)

![figure](https://www.bleepstatic.com/images/news/security/l/linux/anacron-backdoor/anacron-backdoor.jpg)

#LinuxSecurity #PrivilegeEscalation #Debian

---

*Source: [Google finds year-old Anacron backdoor affecting Debian, Ubuntu, Kali Linux](https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/)*
