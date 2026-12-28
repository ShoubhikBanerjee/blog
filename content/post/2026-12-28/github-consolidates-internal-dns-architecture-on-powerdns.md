---
title: "GitHub Consolidates Internal DNS Architecture on PowerDNS"
slug: "github-consolidates-internal-dns-architecture-on-powerdns"
description: "GitHub's Edge Foundation team rearchitected the company's internal DNS infrastructure to simplify operations and improve reliability. The new system, code-named Excelsior, consolidates multiple..."
date: 2026-12-28T22:12:55+05:30
tags: [GitHub, DNS, Infrastructure, EdgeFoundation]
categories: ["AI", "Infrastructure", "Engineering", "DevOps"]
image: "https://blog.github.com/media/blog/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/header.png"
author: "Shoubhik Banerjee"
draft: false
---

# GitHub Consolidates Internal DNS Architecture on PowerDNS

GitHub's Edge Foundation team rearchitected the company's internal DNS infrastructure to simplify operations and improve reliability. The new system, code-named Excelsior, consolidates multiple independently operated components into a single, coherent platform built on PowerDNS.

## 🔍 Overview

GitHub's infrastructure has evolved significantly, expanding from bare-metal data centers into Azure. This growth increased the complexity of maintaining a reliable DNS infrastructure. The previous architecture was fragile because a single lookup could depend on three distinct internal DNS systems, each with different responsibilities, making troubleshooting difficult when failures occurred.

## 🧩 How It Works

The new Excelsior architecture standardizes the entire stack on PowerDNS to reduce operational complexity. This consolidation replaces three separately operated systems with a single platform, reducing the required footprint to one machine per deployment.

*   **PowerDNS Recursor**: Replaced Unbound, serving as the recursive resolver and caching layer.
*   **PowerDNS Authoritative Server**: Replaced NSD and the previous authoritative PowerDNS layer, acting as the hidden primary and source of authoritative DNS data.

To distribute state across Excelsior hosts, the team utilizes Lightning Stream, an open-source PowerDNS tool that synchronizes PowerDNS Authoritative LMDB databases through shared object storage. For internet-facing zones, GitHub continues to use Amazon Route 53 and NS1 as external authoritative providers to maintain redundancy outside its own infrastructure.

## ⚙️ Key Details

Before routing production traffic to the new stack, the team validated its behavior using dnstap. This tool was central to the validation process, allowing the team to use shadowing capabilities to duplicate real DNS queries and send copies to the new PowerDNS stack. While the existing stack continued to provide client-facing responses, this process generated evidence that the consolidated stack behaved correctly and could handle production demand.

## 💡 Why It Matters

By consolidating the DNS stack, GitHub has made it easier to diagnose failures and manage changes. The new architecture reduces the dependencies that previously made recovery complicated and helps ensure a more resilient DNS infrastructure as the platform continues to grow.

![figure](https://blog.github.com/media/blog/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/legacy-dns.png)

![figure](https://blog.github.com/media/blog/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/excelsior.png)

![figure](https://blog.github.com/media/blog/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/shadowing-traffic.png)

#GitHub #DNS #Infrastructure #EdgeFoundation

---

*Source: [Re-architecting GitHub’s DNS: Building a simpler, more resilient stack](https://blog.github.com/engineering/architecture-optimization/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/)*
