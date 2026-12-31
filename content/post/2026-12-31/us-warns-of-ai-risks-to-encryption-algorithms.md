---
title: "US warns of AI risks to encryption algorithms"
slug: "us-warns-of-ai-risks-to-encryption-algorithms"
description: "The US government is warning that mathematical discoveries made by AI labs put some widely used encryption algorithms at risk, including elliptic curve cryptography that helps secure web traffic,..."
date: 2026-12-31T18:08:56+05:30
tags: [AI, Encryption, Cybersecurity, PostQuantumCryptography, TLS]
categories: ["AI", "Artificial Intelligence", "Cybersecurity", "Encryption", "Government"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/30/WeakCrypto01.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# US warns of AI risks to encryption algorithms

The US government is warning that mathematical discoveries made by AI labs put some widely used encryption algorithms at risk, including elliptic curve cryptography that helps secure web traffic, software, and remote logins.

## 🔍 Overview
- Five U.S. federal agencies responsible for national intelligence, cybersecurity strategy, digital defense, and technical standards have issued a joint statement warning about the risks posed by AI labs.
- The agencies have called for an accelerated transition to post-quantum cryptography (PQC), urging organizations to make it a priority and act with greater urgency.

## ⚙️ Key details
- The agencies have named the algorithms that should be replaced on an accelerated timeline:
  - DSA (Digital Signature Algorithm)
  - Deprecated Diffie-Hellman groups (such as IKE groups 22, 23 and 24)
  - Elliptic Curve Pairing-based cryptography
  - Cryptography based on Prime Field Elliptic Curves other than P-384 or P-521 (such as EC DH P-256, EC DSA P-256, or Ed25519)
- The agencies described DSA, the deprecated Diffie-Hellman groups, and pairing-based cryptography as "the most vulnerable" and said they should be mitigated immediately.
- The elliptic curves have the broadest impact: P-256 underpins many TLS connections and digital certificates, while Ed25519 is commonly used for SSH keys and software signing.
- Anthropic and OpenAI have confirmed that they independently discovered weaknesses while testing unreleased AI models.
- The companies said that the flaws lie in the mathematical foundations rather than in the software itself, but did not name all affected algorithms.
- The U.S. agencies' statement does not explain the weaknesses, say how practical an attack would be, or report any exploitation.
- On December 2, ONCD, NSA, and CISA said the advances did not pose an immediate and widespread threat.
- The agencies urged organizations to move to NIST's post-quantum cryptography standards, which OpenAI and Anthropic say are not affected by their discoveries.
- Google has already announced that starting March 15, 2027, Chrome will block website certificates if any certificate authority (CA) in their chain uses an ECDSA P-256 key.

## 💡 Why it matters
- The agencies are calling for an accelerated transition to post-quantum cryptography (PQC), urging organizations to make it a priority and act with greater urgency.
- The change applies to certificates that chain to a root in the Chrome Root Store, not to locally trusted private PKIs.
- According to Google, P-256 CAs accounted for about 25% of the unexpired TLS certificates trusted by Chrome as of December 2, although more than 99% of those were due to expire before the deadline.

![figure](https://www.bleepstatic.com/c/w/Secure-Dev-Toolkit_970.jpg)

#AI #Encryption #Cybersecurity #PostQuantumCryptography #TLS

---

*Source: [NSA confirms weaknesses in ECC, DSA, and Diffie-Hellman cryptography](https://www.bleepingcomputer.com/news/security/nsa-confirms-weaknesses-in-ecc-dsa-and-diffie-hellman-cryptography/)*
