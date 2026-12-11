---
title: "Meta Uses Oblivious HTTP to Shield User Identity in WhatsApp and Messenger"
slug: "meta-uses-oblivious-http-to-shield-user-identity-in-whatsapp-and-messenger"
description: "Meta is deploying Oblivious HTTP (OHTTP) across select features in WhatsApp and Messenger to separate a user's identity from the requests they make, ensuring that no single party—including Meta or..."
date: 2026-12-11T18:15:43+05:30
tags: [OHTTP, Privacy, Meta, WhatsApp, Messenger, Cryptography]
categories: ["AI", "Privacy Engineering", "Cryptography", "AI Systems", "Product Security"]
image: "https://engineering.fb.com/wp-content/uploads/2026/12/OHTTP-at-Meta.png"
author: "Shoubhik Banerjee"
draft: false
---

# Meta Uses Oblivious HTTP to Shield User Identity in WhatsApp and Messenger

Meta is deploying Oblivious HTTP (OHTTP) across select features in WhatsApp and Messenger to separate a user's identity from the requests they make, ensuring that no single party—including Meta or third-party intermediaries—can link a user's identity to their request.

## 🔍 Overview

OHTTP adds a layer of privacy protection on top of existing Privacy Enhancing Technologies (PETs) like the Anonymous Credential Service (ACS). While ACS already provides robust protections for user data, OHTTP specifically reduces the ability of any single party to directly link a user's identity to the contents of their requests. This matters because IP addresses can be used to re-identify users even when other direct identifiers are removed.

OHTTP powers a range of privacy-sensitive features across Meta's products and supports non-targetability: an attacker should not be able to target a particular user for compromise without attempting to compromise the entire Private Processing system.

## 🧩 How it works

OHTTP follows the IETF standard (RFC 9458) and the high-level flow is as follows:

- Users first fetch the OHTTP and ACS key configurations from a third-party provider, then verify the included signature (generated using a Meta-owned key) to confirm the material came from Meta and has not been altered.
- Users build an HTTP message with their request and encode it in binary format.
- They encrypt it to Meta's server using hybrid public key encryption (HPKE).
- The encrypted request is sent through a third-party OHTTP relay.
- The relay sees the source IP address and the headers of the outer HTTP message, which do not contain any direct user identifiers.
- Meta's server receives the request from the relay and cannot see the user's source IP address; the request appears to come from the relay instead.
- Users authenticate themselves through an authenticated connection and obtain anonymous credentials from ACS, then use those credentials to authenticate subsequent OHTTP requests without revealing their identity. No identifiable information is included in requests during session establishment.

Routing requests through a third-party OHTTP relay hides the user's IP address from Meta's infrastructure, and Meta and WhatsApp do not know which user initiated the request while it is being routed.

## ⚙️ Key details

- **Standard**: OHTTP follows the published IETF standard (RFC 9458) and is built on modern cryptographic standards defined by the IETF.
- **Non-targetability**: Users fetch configurations and cryptographic keys directly from a single endpoint hosted by a third-party provider, preventing Meta from distributing user-specific configurations and keys. Meta includes a signature so users can verify the material's origin.
- **Chunked OHTTP**: An extension of the OHTTP protocol that supports chunked message encoding and streaming of responses. It breaks large HTTP messages into smaller chunks that can be processed and transmitted incrementally, improving latency and resource utilization for content-heavy AI interactions such as Private Processing features.
- **Streaming responses**: The protocol supports advanced features like streaming responses, allowing efficient delivery of large, real-time data without sacrificing privacy.
- **Security hardening**: Meta uses a single public endpoint to limit the relay's ability to infer which products or features users are accessing, and ensures that request headers expose no information beyond what is needed to route the request.

## 💡 Why it matters

OHTTP is designed to support content-heavy AI interactions, including Private Processing features. By hiding the user's IP address from Meta's servers and preventing any single party from linking identity to request content, OHTTP reduces the re-identification risk that arises from IP addresses and other metadata. Combined with ACS anonymous credentials, it gives users a stronger guarantee that their privacy-sensitive interactions—particularly those involving AI features in WhatsApp and Messenger—remain untraceable to a single identifiable person.

![figure](https://engineering.fb.com/wp-content/uploads/2026/12/OHTTP-at-Meta-image1-e1796837384569.jpg)

![figure](https://engineering.fb.com/wp-content/uploads/2022/12/ACS-Hero_Final.jpg?w=580&h=326&crop=1)

#OHTTP #Privacy #Meta #WhatsApp #Messenger #Cryptography

---

*Source: [Oblivious HTTP (OHTTP): Raising the Bar for Privacy at Meta](https://engineering.fb.com/2026/12/10/security/oblivious-http-ohttp-raising-the-bar-for-privacy-at-meta/)*
