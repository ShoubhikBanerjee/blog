---
title: "Anthropic's Lattice Research Does Not Threaten Current Post-Quantum Crypto"
slug: "anthropic-s-lattice-research-does-not-threaten-current-post-quantum-crypto"
description: "On November 30, Anthropic published several math papers about lattice-based cryptography. The main paper uncovers new strategies that may help tackle the lattice-based math problems underlying ML-DSA..."
date: 2026-12-01T12:07:23+05:30
tags: [Anthropic, PostQuantumCrypto, LatticeCryptography, AI, Cloudflare]
categories: ["AI", "Cryptography", "Artificial Intelligence", "Security", "Quantum Computing"]
image: "https://blog.cloudflare.com/_emdash/api/media/file/01M8QJXW0E4RW71HTFT8ACHWK7.01M8QJXWCS3RQB5EK0Y3PXPZKR.png"
author: "Shoubhik Banerjee"
draft: false
---

# Anthropic's Lattice Research Does Not Threaten Current Post-Quantum Crypto

On November 30, Anthropic published several math papers about lattice-based cryptography. The main paper uncovers new strategies that may help tackle the lattice-based math problems underlying ML-DSA and ML-KEM, two widely used post-quantum cryptography algorithms.

## 🔍 Overview

The research is purely theoretical and does not impact the security of deployed cryptosystems. Your encrypted data, Internet connections, and infrastructure protected by Cloudflare remain safe. Cloudflare notes that it began its migration to post-quantum cryptography in 2019, enabled post-quantum encryption for all websites and APIs in 2022, and as of the publication date, 73% of human traffic to Cloudflare is post-quantum encrypted.

## 🧩 How it works

Anthropic’s research describes quantum algorithms for solving problems behind the security of the ML-KEM encryption and ML-DSA signature scheme, specifically Module-LWE (learning with errors) and Module-SIS (short integer solutions). An efficient solver for Module-LWE or Module-SIS would undermine ML-DSA’s security, while ML-KEM only relies on Module-LWE. 

However, the algorithms require a quantum computer of humongous size, with at least billions of logical quantum bits (qubits) for a straightforward implementation. In comparison, today’s quantum computers have of the order of thousands of qubits, and a 10× to 100× scaling is necessary to break classical cryptography. 

## ⚙️ Key details

- The actual speed-up of the new algorithms only materializes at a very large scale, or asymptotically, and is impractical for realistic instances.
- Executing the algorithm on parameters deployed in practice would require more resources than are available in our galaxy.
- When scaling up the security level of ML-KEM and ML-DSA, the complexity is not quasi-polynomial, but exponential.
- Attacking ML-DSA or ML-KEM using the new attack would be orders of magnitude slower than with the best known classical (non-quantum) attacks.
- Based on the paper’s estimates, the actual complexity to attack ML-DSA would be of the order of 2x, for values of x greater than a thousand, whereas the target security level is 2^128 for the smaller ML-DSA instance.
- Anthropic's results do not indicate a fundamental flaw in ML-KEM or ML-DSA.

## 💡 Why it matters

AI-assisted cryptanalysis may shave off a bit of security, but standards are deliberately chosen with security margins to withstand the test of time and improved attacks. AI does not change whether a cryptographic system is secure; it changes how quickly we understand its exact security level against classical and quantum attacks. If a cryptosystem is fundamentally secure, no AI or quantum computer will ever break it. 

Anthropic’s other contributions include encouraging results for lattice-based cryptography, such as better foundations for the LWE and SIS problems with a more accurate description of their connection with worst-case lattice problems, and faster algorithms for other lattice problems that do not extend to the current post-quantum crypto standards.

#Anthropic #PostQuantumCrypto #LatticeCryptography #AI #Cloudflare

---

*Source: [Post-quantum cryptography is still safe](https://blog.cloudflare.com/pq-is-still-safe/)*
