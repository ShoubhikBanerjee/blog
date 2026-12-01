---
title: "Rumors of AI Cryptanalytic Breakthroughs Spark Cryptography Concerns"
slug: "rumors-of-ai-cryptanalytic-breakthroughs-spark-cryptography-concerns"
description: "A frontier lab is rumored to be sitting on a mathematical breakthrough that makes factoring large numbers far easier than previously thought. The report sent the computer science world into a frenzy..."
date: 2026-12-01T06:13:27+05:30
tags: [Cryptography, AISecurity, RSA, PostQuantum, Anthropic, OpenAI]
categories: ["AI", "Cryptography", "Artificial Intelligence", "Cybersecurity", "Technology"]
image: "https://wp.technologyreview.com/wp-content/uploads/2026/11/encryption.jpg?resize=1200,600"
author: "Shoubhik Banerjee"
draft: false
---

# Rumors of AI Cryptanalytic Breakthroughs Spark Cryptography Concerns

A frontier lab is rumored to be sitting on a mathematical breakthrough that makes factoring large numbers far easier than previously thought. The report sent the computer science world into a frenzy of speculation over the weekend, drawing comment from Elon Musk and warnings that financial data could be at risk.

## 🧩 How it works

- Last week, the influential computer scientist and blogger Scott Aaronson posted that he was “virtually certain” the frontier AI labs Anthropic and OpenAI had one or more “bombshells” that could be relevant to cryptanalysis, the study of breaking codes.
- The story coalesced into a rumor that AI had made a breakthrough in the challenge of breaking numbers down into their smallest prime factors.
- Every RSA key starts with two large secret prime numbers, which are multiplied together to create a public key.
- Multiplying two numbers together is easy, but working backwards from the product to find them is exceptionally hard.
- There is already an algorithm—Shor’s algorithm—that can do factoring in polynomial time, but it requires a quantum computer that has not yet been built.

## ⚙️ Key details

- It is also rumored that elliptic curve cryptography, another widely used form of encryption, could be under threat.
- Another rumor suggests that lattice-based cryptography, which has been used as a replacement for RSA in some post-quantum cryptography systems, could be under threat.
- Most notably, the Riemann hypothesis—arguably the most important unsolved problem in math—was solved by a mathematician employed by Anthropic, Levent Alpöge, in partnership with Claude.
- In September, an Anthropic engineer named Steve Weis used Claude to help factor a 270-digit number—although he did it not by discovering a new algorithm but by using AI to help coordinate computing capacity.
- Earlier this month, researchers at Google DeepMind reported that AI agents working under human supervision had found two weaknesses in 1,024-bit RSA systems.
- The newly formed Cryptography Incident Review Group (CIRG) will review any cryptanalytic results discovered by AI systems.
- Public-key cryptography has a much higher math-to-muddle ratio—making those algorithms easier targets for superhuman mathematical research techniques.
- Of those, the new post-quantum lattice-based algorithms are easier targets than algorithms that have been around since the 1970s like RSA and Diffie-Hellman.

## 💡 Why it matters

- Even if AI has discovered an algorithm that can solve factoring in polynomial time—and right now there’s no evidence of that beyond rumors—it doesn’t necessarily mean the algorithm will actually be able to factor large numbers quickly enough to be useful.
- It could still take thousands of years of computing time on the world’s best supercomputer, which—no offense—no one is going to be deploying to crack into your Instagram DMs.
- Much of today’s web traffic has already switched over to post-quantum key exchange, which doesn’t rely on factoring.
- Large messaging platforms like iMessage and WhatsApp don’t rely on RSA either.
- LLMs can draw on knowledge across more specialties than any individual human, so it is possible for LLMs to connect different areas of understanding in order to yield new results.
- If that happens, we will face a world without strong public-key cryptography.
- In the 1980s, Kerberos was an all-symmetric authentication and encryption system.
- More recently, the GSM cellular standard does both authentication and key distribution at scale with only symmetric cryptography.
- Symmetric cryptography is so much nonlinear muddle, so easy to make more complex, and so easy to increase key length, that this future is unimaginable.
- One-time pads might be theoretically secure, but in practical terms they are unusable for anything other than specialized niche applications.

![figure](https://wp.technologyreview.com/wp-content/uploads/2026/11/encryption.jpg)

#Cryptography #AISecurity #RSA #Post-Quantum #Anthropic #OpenAI

---

*Source: [Here’s what you need to know about AI’s potential threat to encryption](https://www.technologyreview.com/2026/11/30/1150115/explain-ai-potential-threat-encryption/)*
*Source: [Will AI Break Cryptography This Week? - Schneier on Security](https://www.schneier.com/blog/archives/2026/11/will-ai-break-cryptography-this-week.html)*
