---
title: "NSA Issues Guidance on Post-Quantum Cryptography Migration and Snyk Integrates Support"
slug: "nsa-issues-guidance-on-post-quantum-cryptography-migration-and-snyk-integrates-support"
description: "On 2 December, the NSA published guidance titled Immediate Actions Push Toward PQC and a press release urging organizations to accelerate their move to post-quantum cryptography (PQC), meaning..."
date: 2026-12-16T06:10:58+05:30
tags: [postquantum, cryptography, NSA, Snyk, PQC, security]
categories: ["AI", "Cybersecurity", "Artificial Intelligence", "Technology Policy", "Software Development"]
image: "https://res.cloudinary.com/snyk/image/upload/v1671633728/wordpress-sync/feature-5FoCS.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# NSA Issues Guidance on Post-Quantum Cryptography Migration and Snyk Integrates Support

## 📢 NSA Publishes Post-Quantum Cryptography Guidance
On 2 December, the NSA published guidance titled Immediate Actions Push Toward PQC and a press release urging organizations to accelerate their move to post-quantum cryptography (PQC), meaning algorithms designed to resist quantum attacks, and to migrate away from vulnerable ones such as RSA and elliptic curves.

## 📋 Joint Statement on Threat Assessment
At the same time, a joint statement from ONCD, NSA, and CISA says there is no "immediate and widespread threat."

## 🔐 Private Sharing by Frontier AI Companies
The NSA said frontier AI companies had privately shared findings about cryptography research, which were reinforced by a joint statement from major technology companies.

## 🗓️ Executive Order Deadlines
In June, Executive Order 14412 set post-quantum deadlines for federal systems and asked CISA to define the minimum elements of a cryptographic bill of materials (CBOM).

## 📄 Vendor Guidance Document
Later, in November, the NSA joined CISA and Australia's ASD in publishing a document containing post-quantum questions to ask your vendors.

## 🔎 Algorithms to Inventory
The new guidance also specifies what to look for during that inventory: DSA, EdDSA, ECDH, and ECDSA on any curve other than P-384 or P-521, deprecated Diffie-Hellman groups, and pairing-based cryptography.

In practice, that includes common choices such as P-256, X25519, and Ed25519. It does not say the flagged algorithms are weak. It sets no new deadline. It does not say what the AI companies found. It does not specify what a vulnerability (if any) means.

## 🛡️ Snyk Code Adds New Rule
On 4 December, Snyk Code announced support for the Use of non-post-quantum cryptography, a rule that reports on public-key cryptography listed in the NSA guidance as migration targets.

## 📊 Rule Capabilities
It is available to every Snyk Code customer in 21 languages, in SCM imports, pull request checks, the Snyk CLI, and IDEs. Each occurrence appears as a low-severity finding that names the algorithm. The rule reports: RSA and Diffie-Hellman keys below 3072 bits, deprecated Diffie-Hellman groups, elliptic curves other than P-384 and P-521, DSA, EdDSA, and pairing-based cryptography.

## 🐛 Classification and Purpose
The finding is classified under CWE-327 and flags cryptography that may not withstand quantum computing, recommending migration to a quantum-resistant option. In the Snyk UI and your IDE, it also links to the NSA guidance with a short summary of the rule. Low severity is deliberate. A finding indicates that your code uses an algorithm that requires a migration plan. It does not say your code is vulnerable today, and it is meant to inform your planning, not block your pipeline.

## 🔍 Detection Method
To find an algorithm, Snyk Code looks for a call that creates cryptography with a supported library, such as generating an RSA key, and checks the key size in that call.

#postquantum #cryptography #NSA #Snyk #PQC #security

---

*Source: [Plan Your Post-Quantum Migration | Snyk](https://snyk.io/blog/planning-your-post-quantum-migration-snyk/)*
