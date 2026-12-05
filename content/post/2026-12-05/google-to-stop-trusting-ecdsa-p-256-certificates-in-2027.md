---
title: "Google to Stop Trusting ECDSA P-256 Certificates in 2027"
slug: "google-to-stop-trusting-ecdsa-p-256-certificates-in-2027"
description: "Google has announced that Chrome will stop trusting digital certificates issued by certificate authorities using ECDSA P-256 keys starting March 2027. This move aims to accelerate the industry's..."
date: 2026-12-05T18:06:40+05:30
tags: [GoogleChrome, ECDSAP256, PostQuantum, Cybersecurity, NSA, Cryptography]
categories: ["AI", "Cybersecurity", "Cryptography", "Post-Quantum"]
image: "https://www.bleepstatic.com/content/hl-images/2021/09/23/Chrome.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Google to Stop Trusting ECDSA P-256 Certificates in 2027

Google has announced that Chrome will stop trusting digital certificates issued by certificate authorities using ECDSA P-256 keys starting March 2027. This move aims to accelerate the industry's transition to post-quantum cryptography in response to a massive undisclosed cryptographic discovery affecting current algorithms.

## 📅 Timeline

- **Effective Date:** March 15, 2027
- **Action:** Chrome will cease trusting Certificate Authority (CA) keys using ECDSA P-256 (secp256r1).
- **User Experience:** After this date, Chrome will display a full-page security warning to users visiting websites with impacted certificate chains.

## 🔒 Certificates & Risks

- **Verification:** Browsers use digital certificates signed by trusted Certificate Authorities (CAs) to verify website identity over HTTPS.
- **Function:** These certificates rely on cryptographic keys to secure communications and verify digital signatures more efficiently than traditional RSA methods.
- **Critical Risk:** If an attacker compromises a CA's private key, they can generate certificates that impersonate legitimate websites.

## 🌐 Impacted Websites

BleepingComputer’s analysis identified numerous prominent entities currently utilizing certificate chains containing P-256 CA keys:

| Website Name | Type |
| :--- | :--- |
| Google | |
| Cloudflare | |
| OpenAI | |
| ChatGPT | |
| xAI | |
| Grok | |
| Anthropic's API | |
| FBI | |

## 🛡️ Post-Quantum Transition

- **Mitigation:** Website operators are advised to contact their certificate authority or hosting provider to obtain replacement certificates before the deadline.
- **Future Standards:** Google is working with CAs to introduce support for Merkle Tree Certificates (MTCs) early next year.
- **Traffic Protection:** The company strongly encourages the adoption of hybrid ML-KEM key agreement to secure HTTPS traffic against emerging threats.

## 🚨 Cryptographic Discovery Context

- **NSA Warning:** The announcement follows a warning from the U.S. National Security Agency urging a speed-up in migration to post-quantum cryptography for national security systems.
- **Disclosure:** AI companies have reported a recent cryptographic discovery affecting current systems to the U.S. government, though specific algorithms were not identified.
- **Joint Response:** Major technology firms (including Amazon, Apple, Microsoft, and Oracle) issued a joint statement emphasizing the need to heed warnings while maintaining current system security.
- **Expert Insight:** Cryptographer Bruce Schneier reported hearing from a reliable source that ECC P-256 had been broken, though he noted caution regarding the technical details and definition of "broken."

![figure](https://www.bleepstatic.com/images/news/security/c/cryptography/google-block-p-256/fbi-cert-chain.jpg)

#GoogleChrome #ECDSA-P256 #PostQuantum #Cybersecurity #NSA #Cryptography

---

*Source: [Google Chrome to block ECDSA P-256 CA certs amid cryptography warnings](https://www.bleepingcomputer.com/news/security/google-chrome-to-block-ecdsa-p-256-ca-certs-amid-cryptography-warnings/)*
