---
title: "We Are Advancing Our Migration to Hybrid Post-Quantum Protection Across WhatsApp"
slug: "we-are-advancing-our-migration-to-hybrid-post-quantum-protection-across-whatsapp"
description: "We are progressing our post-quantum cryptography (PQC) migration, with plans to complete planned mitigations by the end of 2027. This effort focuses on immediately securing critical systems and..."
date: 2026-12-22T22:07:06+05:30
tags: [PostQuantumCryptography, WhatsApp, InformationSecurity, DataProtection]
categories: ["AI", "Cryptography", "Information Security", "Communications Tech"]
image: "https://engineering.fb.com/wp-content/uploads/2026/12/Acclerating-Post-Quantum-Cryptography-Migration-1.png"
author: "Shoubhik Banerjee"
draft: false
---

# We Are Advancing Our Migration to Hybrid Post-Quantum Protection Across WhatsApp

We are progressing our post-quantum cryptography (PQC) migration, with plans to complete planned mitigations by the end of 2027. This effort focuses on immediately securing critical systems and products against the potential threat of future quantum computers capable of breaking classical public-key algorithms. As part of these updates, we have begun rolling out hybrid post-quantum protection in WhatsApp's end-to-end encryption and plan to bring signature and trust-system migration forward alongside encryption.

## 🔍 Overview

Our migration direction remains the same: to use NIST-standardized PQC through reviewed hybrid implementations. Encryption has been our priority until now because of the threat of "store now, decrypt later" (SNDL) attacks, where an attacker collects encrypted traffic today and attempts to decrypt it later once a sufficiently capable quantum computer is available. To counter this, the connection between our apps and our messaging servers on WhatsApp already utilizes hybrid post-quantum protection at the transport layer, and we have begun rolling out hybrid protection in WhatsApp's end-to-end encryption.

## 🛡️ Hybrid Protection and Algorithms

A reviewed hybrid implementation combines classical and post-quantum algorithms so that protection survives while at least one component remains secure against the attacker. In scenarios where a use case cannot support a hybrid model, such as certain PKI deployments, utilizing a post-quantum algorithm on its own can be the right path.

| Algorithm / Scheme | Primary Role | Details |
| :--- | :--- | :--- |
| ML-KEM | Key establishment | Helps establish encryption keys |
| ML-DSA | Digital signature | Provides digital signatures |
| HQC | Key establishment | A non-lattice scheme selected by NIST for ongoing standardization |
| SLH-DSA | Digital signature | A standardized hash-based signature scheme |

Additionally, an independent CIRG assessment of Anthropic's lattice research has found that the reported quantum attack is impractical at current ML-KEM and ML-DSA parameters, and recommends continuing the migration.

## ⚙️ Implementing Cryptographic Agility

To support long-term security, we are focusing on cryptographic agility—designing systems so algorithms can change without rebuilding the entire application. This flexibility is enabled by:

* **Flexible Design**: Using shared APIs, versioned formats, compatible consumers, and managed key rotation.
* **Diverse Foundations**: The ability to adopt alternative algorithms on different mathematical foundations, such as HQC and SLH-DSA.
* **Automated Audits**: Our PQC inventory scans our codebase daily for new uses of RSA and elliptic-curve cryptography. This scanner turns actionable findings into migration tasks for the code owners, pointing to the code that needs to change and explaining how to transition to vetted hybrid implementations.

![figure](https://engineering.fb.com/wp-content/uploads/2026/04/PQC-Readiness-Hero-option2.png?w=580&h=326&crop=1)

![figure](https://engineering.fb.com/wp-content/uploads/2024/08/Meta-Tech-Podcast-Post-quantum-readiness.webp?w=580&h=326&crop=1)

#PostQuantumCryptography #WhatsApp #InformationSecurity #DataProtection

---

*Source: [Accelerating Meta’s Migration to Post-Quantum Cryptography](https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/)*
