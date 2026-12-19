---
title: "RIPE NCC RPKI Trust Anchor Certificate Incident Analysis"
slug: "ripe-ncc-rpki-trust-anchor-certificate-incident-analysis"
description: "On November 18, 2026, an issue occurred with the renewal of the RIPE Network Coordination Centre (NCC)’s Resource Public Key Infrastructure (RPKI) trust anchor (TA) certificate, causing RPKI..."
date: 2026-12-19T18:07:37+05:30
tags: [RPKI, RIPENCC, BGP, Networking, Security]
categories: ["AI", "Network Security", "Internet Infrastructure", "Routing Protocols"]
image: "https://blog.cloudflare.com/_emdash/api/media/file/01MA504YM7XAEJE7CPTZARF1QZ.png"
author: "Shoubhik Banerjee"
draft: false
---

# RIPE NCC RPKI Trust Anchor Certificate Incident Analysis

On November 18, 2026, an issue occurred with the renewal of the RIPE Network Coordination Centre (NCC)’s Resource Public Key Infrastructure (RPKI) trust anchor (TA) certificate, causing RPKI validation to break for many networks using certain relying party software.

## 🔍 Overview
- The RIPE NCC is the Regional Internet Registry (RIR) for Europe, the Middle East, and parts of Central Asia.
- On November 18, 2026, the trust anchor certificate was signed with a validity period starting at 14:25:43 UTC, but entered the publication process at 14:10:02 UTC that same day.
- This resulted in the certificate being visible to relying parties for up to 15 minutes before it was valid.

## 🧩 How it works
- A Relying Party starts its validation process by downloading the TA certificate for each trust anchor from a well-known URL specified in the Trust Anchor Locator (TAL) file.
- For RIPE NCC, this is an HTTPS URL, with rsync as a backup.
- Elsewhere in the RPKI, when a manifest is invalid or incomplete, the RP should continue to use the most recent validated manifest and objects (the “failed-fetch” behavior defined in RFC 9286).
- The TA certificate was the only object in RPKI with no such behavior defined, and because it sits at the root of the tree, any failure causes everything under that trust anchor to disappear from validation results.

## ⚙️ Key details
- Initial RPKI standards used only rsync for these URLs, leaving an opening for attackers to switch certificates, and while HTTPS was added in 2019 (RFC 8630), attackers can still force a downgrade to rsync.
- In February 2022, the risk of an invalid trust anchor certificate was disclosed to RP developers along with mitigations, leading to RFC 10097 published on November 18, 2026.
- RFC 10097 defines tiebreaking rules to mitigate replay attacks involving old certificates or not-yet-valid certificates breaking validation.
- Routinator had the biggest market share and had not yet implemented RFC 10097 at the time of the incident.
- The second most widely implemented software, rpki-client, had been patched since version 9.1 released in June 2024.
- BGP data analysis was performed using data from all Routing Information Service (RIS) collectors by parsing all BGP messages, including notification and state-change messages.

#RPKI #RIPENCC #BGP #Networking #Security

---

*Source: [Observing BGP during an RPKI outage](https://blog.cloudflare.com/bgp-during-rpki-outage/)*
