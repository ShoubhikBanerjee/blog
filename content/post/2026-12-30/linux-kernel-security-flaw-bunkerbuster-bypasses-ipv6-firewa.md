---
title: "Linux Kernel Security Flaw BunkerBuster Bypasses IPv6 Firewalls"
slug: "linux-kernel-security-flaw-bunkerbuster-bypasses-ipv6-firewalls"
description: "A 12-year-old Linux kernel security flaw dubbed BunkerBuster allows remote attackers to bypass host-based IPv6 firewall rules and reach internal or restricted network services like SSH. Tokyo-based..."
date: 2026-12-30T22:08:50+05:30
tags: [Linux, Cybersecurity, IPv6, Kernel, Vulnerability]
categories: ["AI", "Cybersecurity", "Operating Systems", "Software Development"]
image: "https://www.bleepstatic.com/content/hl-images/2026/10/29/Linux.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Linux Kernel Security Flaw BunkerBuster Bypasses IPv6 Firewalls

A 12-year-old Linux kernel security flaw dubbed BunkerBuster allows remote attackers to bypass host-based IPv6 firewall rules and reach internal or restricted network services like SSH. Tokyo-based cybersecurity firm Ikotas Labs discovered the vulnerability, tracked as CVE-2026-157642, in the kernel's Netfilter subsystem and submitted a patch.

## 🧩 How it works

- The Linux host firewall checks fields such as protocol and destination port to decide whether to allow a packet through.
- When the kernel reassembles an IPv6 packet containing certain extension headers, it can record the wrong position for the transport header containing the destination port.
- An attacker can exploit this discrepancy to make a packet match traffic the firewall allows, while the server's TCP stack reads the actual destination port from the same packet to connect to the protected service.
- Successful exploitation requires fragmented IPv6 packets from the internet to reach an unpatched Linux host and depends on what other traffic the firewall permits.

## ⚙️ Key details

- Ikotas Labs reproduced the bypass on Ubuntu and Arch Linux, demonstrating that hackers can reach a service blocked by the host firewall over the internet via an IPv6 connection.
- In a video demo targeting an Ubuntu 24.04 LTS server (Linux 6.8.0-147-generic), researchers used ip6tables rules allowing ICMPv6 control traffic while explicitly dropping external connections to TCP port 2222.
- While a standard connection attempt timed out, traffic sent via BunkerBuster bypassed the block, returned the OpenSSH banner, and allowed login as a regular user.

## 🚀 Availability

- Ikotas Labs reported the flaw to Linux kernel developers and submitted a patch for the upstream fix to preserve the correct transport header offset during reassembly.
- A fix based on the security researchers' patch is available in specific Linux versions:

| Kernel Version | Status |
| --- | --- |
| Linux 6.6.166 | Available |
| Linux 6.12.123 | Available |
| Linux 6.18.69 | Available |
| Linux 7.3.10 | Available |
| Linux 7.4 | Available |

- Linux distributions are expected to backport the patch to older supported kernels.

## 💡 Mitigation

- Until each Linux distribution releases a patched kernel, users can temporarily mitigate the flaw by disabling IPv6 packet handling to eliminate exposure to IPv6 fragment reassembly flaws.
- Red Hat warns that disabling IPv6 disables all IPv6 networking capabilities system-wide and will break applications, services, or container networks depending on IPv6 interfaces or loopback connectivity.

#Linux #Cybersecurity #IPv6 #Kernel #Vulnerability

---

*Source: [New BunkerBuster Linux kernel flaw lets attackers bypass firewalls](https://www.bleepingcomputer.com/news/security/new-bunkerbuster-linux-kernel-flaw-lets-attackers-bypass-firewalls/)*
