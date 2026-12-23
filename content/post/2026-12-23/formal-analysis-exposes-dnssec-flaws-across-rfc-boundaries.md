---
title: "Formal Analysis Exposes DNSSEC Flaws Across RFC Boundaries"
slug: "formal-analysis-exposes-dnssec-flaws-across-rfc-boundaries"
description: "Unit 42 conducted research with Purdue University, University of Texas at Dallas, and UC Irvine, resulting in the paper “Mind the Gap: Cross-RFC Formal Analysis Exposes DNSSEC’s Hidden..."
date: 2026-12-23T18:08:20+05:30
tags: [DNSSEC, Cybersecurity, Networking, FormalAnalysis]
categories: ["AI", "Cybersecurity", "Network Security", "Research"]
image: "https://unit42.paloaltonetworks.com/wp-content/uploads/2026/12/01_Listicle_Category_1505x922-1.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Formal Analysis Exposes DNSSEC Flaws Across RFC Boundaries

Unit 42 conducted research with Purdue University, University of Texas at Dallas, and UC Irvine, resulting in the paper “Mind the Gap: Cross-RFC Formal Analysis Exposes DNSSEC’s Hidden Vulnerabilities.” The research models 10 DNSSEC RFCs together and shows that DNSSEC protections can hold within individual RFCs while failing where the RFCs meet in the resolver cache.

## 🔍 Overview

- Unit 42 surveyed 41 DNSSEC-related RFCs, modeled 10 in the SAPIC+ protocol language, and checked 23 security properties using the Tamarin and ProVerif verifiers.
- Out of 23 properties, 17 hold under the modeled assumptions and 6 fail (3 reproduce known attacks and 3 are new flaws).
- Of the 3 new flaws, 1 is against integrity and 2 are against availability.
- The work was presented to the three groups that can act on it in November 2026, with continued presentations throughout 2027.
- Status: NEW.

![Research Diagram](https://unit42.paloaltonetworks.com/wp-content/uploads/2026/12/08_General_Category_1505x922-1-718x440.jpg)

## 🧩 How it works

- In the main flaw, the registrant of a signed child zone makes vulnerable resolvers return forged answers for nonexistent names in its parent zone with the AD bit set.
- A wildcard like `*.example.` answers for nonexistent names, and its RRSIG signature carries a Labels field from which a validator rebuilds the wildcard name.
- RFC 4034 §3.1.3 bounds Labels only from above, and RFC 4035 §5.3.2 rebuilds the name without checking that it stays inside the signer's zone.
- RFC 8198 then lets resolvers answer from cached wildcards and NSEC records, which mark gaps between existing names.
- An attacker controlling the signed child zone `attacker.test.` uses three queries: Q1 poisons the cache by answering `www.attacker.test.` with `6.6.6.6` (signed with Labels set to 1), causing the resolver to cache it as the Secure parent wildcard `*.test.`; Q2 caches a genuine proof via a query for a nonexistent sibling returning the parent's signed NSEC record from `attacker.test.` to `zz.test.`; Q3 forges the answer by having the resolver answer `nope.test.` from its cache with `6.6.6.6` and the AD bit set.
- The attack needs no on-path position, key compromise, or misconfiguration.

## ⚙️ Key details

- Besides the signed child zone, the attack needs only a parent NSEC record covering the target name and a resolver with aggressive synthesis, which all four affected resolvers enable by default.
- Existing parent records stay intact.
- Technitium and Hickory DNS do not synthesize from cached wildcards, marking them as N/A (needing no fix).
- A scan on May 1, 2026, found that 3,742 of 62,618 validating open resolvers (6.0%) synthesized answers from cached NSEC records, though exploitation was not tested.
- A scan of all 1,438 top-level domains (TLDs) on Sept. 9, 2026, found 51 that returned the correct parent NSEC record.
- NSEC3 was in use at 1,309 of the 1,438 TLDs (91.0%), limiting exposure at the top level.
- The other two new flaws make a resolver return NXDOMAIN for existing names by reusing cached denial records outside the conditions that made them trustworthy.
- One availability flaw involves a negative trust anchor (NTA) turning off validation for a zone with broken DNSSEC, allowing an on-path attacker to inject unvalidated denial records during an NTA. PowerDNS Recursor and Technitium kept using them after the NTA ended, and BIND kept them when the NTA expired unless removed by an operator.
- The second availability flaw requires an attacker to supply inconsistent NSEC and NSEC3 proofs for one zone, making Knot Resolver and PowerDNS Recursor deny an existing name.

## 🚀 Availability

- All four affected vendors confirmed the wildcard flaw and released fixes.
- Selected image from the research:

![Parent Diagram](https://unit42.paloaltonetworks.com/wp-content/uploads/2021/07/PANW_Parent.png)

![figure](https://unit42.paloaltonetworks.com/wp-content/uploads/2026/12/08_General_Category_1505x922-1-718x440.jpg)

![figure](https://unit42.paloaltonetworks.com/wp-content/uploads/2021/07/PANW_Parent.png)

#DNSSEC #Cybersecurity #Networking #FormalAnalysis

---

*Source: [A Valid Signature in the Wrong Zone: DNSSEC Insights From ACM CCS 2026, DNS-OARC 47 and IETF 127](https://unit42.paloaltonetworks.com/dnssec-insights-acm-ccs-2026/)*
