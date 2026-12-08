---
title: "AWS KMS Adds ML-KEM Support for Quantum-Resistant Key Exchange"
slug: "aws-kms-adds-ml-kem-support-for-quantum-resistant-key-exchange"
description: "AWS KMS, a managed service for creating and controlling the cryptographic keys that protect data, now supports Module-Lattice-Based Key-Encapsulation Mechanism (ML-KEM). This quantum-resistant..."
date: 2026-12-08T22:07:57+05:30
tags: [AWS, KMS, PostQuantum, MLKEM, Cryptography]
categories: ["AI", "Cryptography", "Cloud Security", "Post-Quantum Computing", "API Development"]
image: "https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/11/27/QuantumComputerShieldAndLatticev2-1260x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# AWS KMS Adds ML-KEM Support for Quantum-Resistant Key Exchange

AWS KMS, a managed service for creating and controlling the cryptographic keys that protect data, now supports Module-Lattice-Based Key-Encapsulation Mechanism (ML-KEM). This quantum-resistant mechanism allows two parties to establish a shared secret, addressing vulnerabilities found in traditional key-establishment primitives.

## 🛡️ Why it matters
Traditional key-establishment primitives like RSA-based key transport and Diffie-Hellman (DH) or Elliptic Curve Diffie-Hellman (ECDH) key agreement are susceptible to a cryptographically relevant quantum computer (CRQC) running Shor’s algorithm. While no such computer is publicly known to exist yet, an adversary can capture key-establishment traffic today and recover the shared secret later if a CRQC becomes available. This threat is known as harvest now, decrypt later. NIST’s strategic cryptographic roadmap in NIST IR 8547 deprecates these primitives after 2030 and disallows them after 2035.

## 🧩 How it works
ML-KEM, standardized by the National Institute of Standards and Technology (NIST) in NIST FIPS 203, is intended to replace traditional key-establishment primitives. AWS KMS protects ML-KEM private keys in FIPS 140-3 Level 3 validated hardware security modules (HSMs).

The process involves two parties, Alice and Bob:
1. Alice creates an asymmetric KMS key with a KeyUsage value of ENCAPSULATE_DECAPSULATE and an ML-KEM key spec. This key can be reused for any number of encapsulation and decapsulation operations.
2. Bob calls Encapsulate on Alice’s KMS key. AWS KMS generates a new random 32-byte shared secret for each call and returns it with its encapsulated (ciphertext) form.
3. Bob keeps the shared secret and sends only the encapsulated form to Alice.
4. Alice calls Decapsulate with her KMS key and the encapsulated shared secret. AWS KMS uses the private key to recover the same 32-byte shared secret that Bob generated.

Bob can also encapsulate a shared secret outside of AWS KMS using his own cryptographic library, such as AWS-LC, OpenSSL, or Bouncy Castle, provided he has access to Alice's public key.

## ⚙️ Key details
ML-KEM support in AWS KMS adds three new key specs and a new key usage:

| Key Spec / Usage | Description |
| :--- | :--- |
| ML_KEM_512 | New key spec |
| ML_KEM_768 | New key spec |
| ML_KEM_1024 | New key spec |
| ENCAPSULATE_DECAPSULATE | New key usage |

This feature also adds two new APIs: Encapsulate and Decapsulate. The examples in this post assume a Linux or macOS shell with AWS Command Line Interface (AWS CLI) version 2.38.6 or later and OpenSSL 3.5 or later.

![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/11/25/awsblogmlkem-pq-hpke-flow-v2-figure-1.png)

#AWS #KMS #PostQuantum #ML-KEM #Cryptography

---

*Source: [Using ML-KEM keys in AWS KMS to replace RSA encryption | Amazon Web Services](https://aws.amazon.com/blogs/security/using-ml-kem-keys-in-aws-kms-to-replace-rsa-encryption/)*
