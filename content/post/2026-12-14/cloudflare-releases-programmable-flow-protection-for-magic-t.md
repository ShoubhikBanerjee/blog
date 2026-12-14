---
title: "Cloudflare Releases Programmable Flow Protection for Magic Transit Customers"
slug: "cloudflare-releases-programmable-flow-protection-for-magic-transit-customers"
description: "Cloudflare has announced the general availability (GA) of Programmable Flow Protection (PFP) for Magic Transit customers. This service allows customers to write custom C programs to decide, on a..."
date: 2026-12-14T22:09:14+05:30
tags: [Cloudflare, DDoSProtection, eBPF, CodingAgents, NetworkSecurity]
categories: ["AI", "Network Security", "AI Agents", "Cloud Computing"]
image: "https://blog.cloudflare.com/_emdash/api/media/file/01M9KRMBNJSAP4GW2JZRCQKMBY.png"
author: "Shoubhik Banerjee"
draft: false
---

# Cloudflare Releases Programmable Flow Protection for Magic Transit Customers

Cloudflare has announced the general availability (GA) of Programmable Flow Protection (PFP) for Magic Transit customers. This service allows customers to write custom C programs to decide, on a packet-by-packet basis, whether incoming UDP traffic to their network passes or drops.

## 🔍 Overview

Programmable Flow Protection is the first DDoS mitigation service that executes customer-written code for their own protocols directly on Cloudflare’s network. First introduced in beta earlier this year, the service is already in production protecting traffic for gaming applications. All Magic Transit customers can now add PFP to their contracts by contacting their account teams.

## ⚙️ How it works

A deployed program is written as a C function named `cf_ebpf_main`. This function receives each incoming UDP packet starting at the IP header and returns either `CF_EBPF_PASS` or `CF_EBPF_DROP`. Cloudflare compiles the program to eBPF and executes it in user space on the server that receives the packet, running after existing DDoS mitigations.

On each server, a packet goes through four distinct steps:

1. Allowlisted sources pass.
2. If the packet does not match the expression of the rule for that data center, it passes.
3. If the program has blocklisted the source IP, the packet drops without executing the program.
4. Otherwise, the program runs, and its verdict is applied.

If a program cannot execute for any reason, Programmable Flow Protection fails open, meaning the packet passes to avoid blocking legitimate traffic.

## 🛠️ Security and verification

To ensure custom code runs safely across shared infrastructure, user-defined code executes solely in user space (never in the kernel) and interacts only with approved helper functions. 

When a program is uploaded, Cloudflare compiles it in a sandbox using clang with a fixed set of flags, and then runs the `pfp-verifier` on the compiled output. Built on PREVAIL, an open-source eBPF verifier based on abstract interpretation, the verifier will only accept the program if it can prove three conditions for every possible input:

* Every memory access stays inside memory the program is allowed to touch.
* Every loop terminates.
* Every path returns a known verdict.

Because of these strict safety checks, programs must validate pointers against `headers.data_end` before parsing header fields. Omitting this check causes the verifier to block the upload, returning the error "Upper bound must be at most packet_size."

## 🚀 Developer tools and resources

Cloudflare provides several tools and updates to assist developers with creating and deploying programs:

* **pfp-tools Repository:** The `cloudflare/pfp-tools` repository contains necessary C headers and the `pfp-verifier`. Both are Apache 2.0 licensed and published on crates.io. It contains five complete programs with a Makefile to compile them and run the verifier.
* **Dashboard and API:** The Cloudflare dashboard now covers the entire workflow: uploading programs, creating rules, and reviewing verdicts by program, rule, and custom tags in Network Analytics. Developers can also use parameter maps to let programs read per-IP values updated through the API.
* **Helper Functions:** Helper functions let programs keep state per source IP or flow, send a challenge back to the client, compute hashes and keyed hashes (supporting BLAKE2b, SHA-256, and SHA-512), and tag packets for Network Analytics.
* **Documentation and AI Agents:** Documentation is organized by task, guiding developers from their first program to a staged rollout. Additionally, a new skill is available to help coding agents write and deploy programs.

#Cloudflare #DDoSProtection #eBPF #CodingAgents #NetworkSecurity

---

*Source: [Programmable Flow Protection is now generally available](https://blog.cloudflare.com/programmable-flow-protection-ga/)*
