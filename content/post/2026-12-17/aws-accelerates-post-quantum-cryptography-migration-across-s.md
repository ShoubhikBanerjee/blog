---
title: "AWS Accelerates Post-Quantum Cryptography Migration Across Services"
slug: "aws-accelerates-post-quantum-cryptography-migration-across-services"
description: "In early December, Amazon, along with other technology providers including Anthropic and OpenAI, joined in support of the U.S. government’s guidance to accelerate the adoption of post-quantum..."
date: 2026-12-17T18:15:59+05:30
tags: [AWS, PostQuantumCryptography, Cybersecurity, Encryption, NIST]
categories: ["AI", "Security", "Cryptography", "Cloud Computing"]
image: "https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/11/18/automated-triage-hero-1260x630.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# AWS Accelerates Post-Quantum Cryptography Migration Across Services

In early December, Amazon, along with other technology providers including Anthropic and OpenAI, joined in support of the U.S. government’s guidance to accelerate the adoption of post-quantum cryptography (PQC). AWS reported that 90 percent of its services already support PQC on their public endpoints, and it is accelerating plans to complete the migration by March 2027.

## 🧩 How it works
AWS structured its PQC migration plan around three primary workstreams:
* **Workstream 1:** Prioritized near-term use cases for PQC migration, completed cryptographic inventory, and planned for all use cases. This included introducing TLS key exchange logging in CloudTrail and service-specific data plane logs to help track outdated clients.
* **Workstream 2:** Protected long-term data confidentiality by rolling out post-quantum (PQ) key exchange across AWS service endpoints, covering all TLS service endpoints, IPsec, SSH, and other protocols. PQ protection was recently added to AWS Site-to-Site VPN and AWS Client VPN, enabling the use of ML-KEM on private gateways or clients.
* **Workstream 3 and 4:** Enabled the establishment of new long-lived roots of trust. AWS Key Management Service (AWS KMS) now supports FIPS 203 and 204 algorithms, specifically Module Lattice-based Key Encapsulation Mechanism (ML-KEM) and Module Lattice-based Digital Signature Algorithm (ML-DSA). To manage latency and performance for larger ML-DSA signatures, the industry is shifting toward Merkle Tree Certificates (MTC) for browser-based workloads.

## ⚙️ Key details
The new Federal Information Processing Standards (FIPS) for PQC are deployed across the industry and ready for widespread use. AWS published its PQC Migration Plan in 2024, emphasizing agility in engineering practices. Current status and capabilities include:
* **Key Exchange:** 90% of services provide PQ key exchange on public endpoints. AWS expects to complete the migration across all public service TLS endpoints and protocols by March 2027.
* **Certification Infrastructure:** AWS Private Certificate Authority (AWS Private CA) supports creating CAs and issuing certificates using ML-DSA. AWS CloudHSM supports ML-DSA signatures. Amazon Certificate Manager (ACM) will provide test infrastructure for MTC in early 2027 and aims to issue post-quantum certificates by December 31, 2027.
* **Authentication:** Most customers authenticate to AWS using SigV4, which is already quantum resistant. Credentials obtained from AWS Identity and Access Management (IAM) over a PQ confidential TLS session provide post-quantum credentials for workloads.
* **Tools and Support:** AWS offers a CISO guide to PQC migration, PQ readiness workshops, and a complimentary tool for virtual private clouds (VPC) to assess application-layer encryption posture on public endpoints.

## 💡 Why it matters
This migration ensures that customer data remains confidential against potential quantum attacks. The success of Workstreams 3 and 4 depends on cross-industry collaboration to demonstrate PQC interoperability in digital certificates in the first half of 2027. AWS routinely updates its Post-Quantum Cryptography page to keep customers informed of progress.

#AWS #PostQuantumCryptography #Cybersecurity #Encryption #NIST

---

*Source: [Accelerating PQC migration on AWS | Amazon Web Services](https://aws.amazon.com/blogs/security/accelerating-pqc-migration-on-aws/)*
