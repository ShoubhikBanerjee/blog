---
title: "Government Report Finds AI Weaknesses in Internet Cryptography"
slug: "government-report-finds-ai-weaknesses-in-internet-cryptography"
description: "Last week, the federal government announced that AI companies had identified weaknesses in some of the cryptography that protects the internet. A December 2nd joint statement from the Office of the..."
date: 2026-12-11T18:15:43+05:30
tags: [Cryptography, AI, QuantumComputing, Security, NSA, CISA]
categories: ["AI", "Cybersecurity", "Cryptography", "Artificial Intelligence", "Quantum Computing"]
image: "https://platform.theverge.com/wp-content/uploads/sites/2/2026/09/STKS533_AI_AGENTS_HACKING_C.png?quality=90&strip=all&crop=0%2C9.9676601489831%2C100%2C80.064679702034&w=1200"
author: "Shoubhik Banerjee"
draft: false
---

# Government Report Finds AI Weaknesses in Internet Cryptography

Last week, the federal government announced that AI companies had identified weaknesses in some of the cryptography that protects the internet. A December 2nd joint statement from the Office of the National Cyber Director (ONCD), the NSA, and CISA clarified that these recent advances "do not present an immediate and widespread threat to that cryptography." The term "widespread" implies that a large number of people, systems, or organizations are affected.

## 🔍 Scope of the Findings

So far, concerned reports only point at asymmetric algorithms, meaning the findings likely do not apply to everything that is encrypted. Symmetric cryptography, which uses the same secret key to encrypt and decrypt data, is not currently flagged in these reports. Symmetric encryption is widely used to protect databases, files, disk drives, and Wi-Fi traffic. The Advanced Encryption Standard (AES) is a widely used symmetric algorithm that, although not designed as a post-quantum algorithm, holds up well against quantum attacks.

## 🧩 How Asymmetric Cryptography Works

Asymmetric cryptography uses two different keys to encrypt and decrypt data: a public and a private key pair. It is used for digital signatures, authentication, encryption, and key exchange, where two parties can agree on a shared secret key over an open network. Because storing large keys is difficult, newer algorithms that allow for shorter keys reduce the data sent over networks and the space needed for storage. There are newer post-quantum algorithms, such as ML-KEM and ML-DSA, meant to replace older standards like RSA and Elliptic Curve Cryptography (ECC).

| Algorithm Type | Examples | Primary Uses |
| :--- | :--- | :--- |
| Asymmetric (Older) | RSA, DSA | Encryption, signatures, authentication |
| Asymmetric (ECC) | ECDSA, EdDSA, ECDH | Digital signatures, key agreement |
| Post-Quantum | ML-KEM, ML-DSA | Replacement for RSA and ECC |

## ⚔️ The Quantum Threat

Classical computers work with bits that can be ones or zeros, while quantum computers work with qubits that can be in a superposition of zero and one. This allows quantum computers to solve some math problems much faster, making older algorithms like RSA and elliptic curve cryptography vulnerable. However, current quantum computers can only perform very simple computations. The US government uses the term “cryptographically relevant quantum computer” to refer to future large-scale machines that could pose these threats. A transition is already underway to swap out older algorithms for those resistant to quantum attacks.

## 💡 Current Status

Some organizations are accelerating the transition to post-quantum algorithms to defend against future threats or because they want to sell to the US government, which requires such protections. Bitcoin uses elliptic curve signatures to sign transactions, allowing anyone to verify that the rightful owner authorized the transaction.

#Cryptography #AI #QuantumComputing #Security #NSA #CISA

---

*Source: [Cryptography for normies](https://www.theverge.com/tech/1053594/explainer-cryptography-terms-elliptic-curve-post-quantum-ai)*
