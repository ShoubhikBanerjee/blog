---
title: "US tech giants urge urgent move to post-quantum encryption amid AI threats"
slug: "us-tech-giants-urge-urgent-move-to-post-quantum-encryption-amid-ai-threats"
description: "An alliance of major US tech companies has called for organizations to swiftly adopt advanced encryption standards, backing US government guidance to bolster protections against evolving threats..."
date: 2026-12-03T18:10:09+05:30
tags: [PostQuantum, Encryption, Cybersecurity, AI, NSA]
categories: ["AI", "Cybersecurity", "Cryptography", "Artificial Intelligence", "Infrastructure"]
image: "https://platform.theverge.com/wp-content/uploads/sites/2/2025/03/STKS505_QUANTUM_COMPUTING_C.jpg?quality=90&strip=all&crop=0%2C10.732984293194%2C100%2C78.534031413613&w=1200"
author: "Shoubhik Banerjee"
draft: false
---

# US tech giants urge urgent move to post-quantum encryption amid AI threats

An alliance of major US tech companies has called for organizations to swiftly adopt advanced encryption standards, backing US government guidance to bolster protections against evolving threats posed by AI. The joint statement, issued by Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle, follows a warning from the US National Security Agency (NSA) regarding unspecified "recent discoveries" that pose a "significant threat to cryptographic systems."

## 📢 The Joint Call for Action

*   The joint statement supports US government guidance urging organizations to move to algorithms in the National Institute of Standards and Technology (NIST) Post-Quantum Cryptography (PQC) standards.
*   The companies state they are working to support organizations and governments in implementing this change across the Internet.
*   A separate joint statement from the NSA, Cybersecurity and Infrastructure Security Agency (CISA), and the Office of the National Cyber Director echoed concerns, noting that mathematical problem-solving capabilities demonstrated by frontier AI models "have real implications" for digital security systems.
*   CISA determined that recent AI advances "do not present an immediate and widespread threat to that cryptography," but asserted that digital infrastructure and cybersecurity capabilities need to be expeditiously upgraded.

## ⚙️ Technical Scope and Migration Details

*   The NSA explicitly called out the P-256 elliptic curve and Ed25519, implicating X25519/Curve25519/Ed25519 along with P-256.
*   The guidance noted that adversaries are already collecting encrypted information to decrypt once capabilities become available.
*   The NSA advised using the X25519MLKEM768 hybrid key exchange, noting it is the most widely available solution.
*   Organizations were directed to record which algorithms each system uses for key establishment, signatures, and certificates, particularly checking for algorithms not approved in CNSA 2.0 or CNSA 1.0, such as DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography.

## 🏢 Cloudflare’s Accelerated Timeline

*   Cloudflare co-founder and CEO Matthew Prince warned on X that "this is no longer a drill" and "Do not ignore this. Do not underestimate it."
*   Prince stated that it is urgent to move encrypted systems to post-quantum standards, which he suggested might be more appropriately called post-AI standards.
*   Cloudflare has accelerated its plan to be fully post-quantum from 2029 to 2027.
*   Currently, 73% of browser-generated connections to Cloudflare are post-quantum encrypted.
*   Cloudflare has deployed post-quantum encryption on the visitor-to-Cloudflare connection by default since 2022.
*   The company plans to mandate that critical vendors use post-quantum cryptography to protect data.
*   All key system components, including the internal certificate authority, support post-quantum cryptography.
*   Cloudflare is ready to issue post-quantum MTC certificates to support the WebPKI and its future Certificate Authority.

## 💡 Context and Rumors

*   The warning followed circulating rumors that Anthropic AI models had cracked a critical encryption standard.
*   Anthropic reported that its internal models had merely flagged security gaps in post-quantum computing instead of breaking them entirely.
*   The NSA stated that frontier AI companies engaged with the US government to responsibly disclose recent discoveries impacting the security of some cryptographic systems currently in use.

![figure](https://blog.cloudflare.com/images/placeholder__cloudflare.png)

#PostQuantum #Encryption #Cybersecurity #AI #NSA

---

*Source: [Anthropic, OpenAI, and others push for urgent upgrade to advanced encryption](https://www.theverge.com/ai-artificial-intelligence/1049263/cisa-anthropic-openai-cryptographic-security-statement)*
*Source: [Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/)*
*Source: [NSA Urging Transition to Post-Quantum Cryptography - Schneier on Security](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)*
