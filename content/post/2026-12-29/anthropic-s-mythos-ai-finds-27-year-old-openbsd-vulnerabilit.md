---
title: "Anthropic's Mythos AI Finds 27-Year-Old OpenBSD Vulnerability"
slug: "anthropic-s-mythos-ai-finds-27-year-old-openbsd-vulnerability"
description: "In April 2026, Anthropic announced that its Mythos model identified a serious vulnerability in OpenBSD, the security-focused open source operating system."
date: 2026-12-29T22:07:55+05:30
tags: [Anthropic, OpenBSD, Security, NielsProvos, bcrypt]
categories: ["AI", "AI Development", "Cybersecurity", "Open Source", "Software Engineering"]
image: "https://blog.github.com/media/blog/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/header.png"
author: "Shoubhik Banerjee"
draft: false
---

# Anthropic's Mythos AI Finds 27-Year-Old OpenBSD Vulnerability

In April 2026, Anthropic announced that its Mythos model identified a serious vulnerability in OpenBSD, the security-focused open source operating system.

## 🔍 The Discovery

The vulnerability was tied to code written by Niels Provos, a prominent figure in security and cryptography. When Provos learned about the finding, he reviewed the Git repository and located a commit from November 1998 where he had added TCP selective and forward acknowledgements.

- The bug remained undiscovered for 27 years.
- Provos noted that "If anybody knows about it, they can bring any of these machines down with just a packet."
- He emphasized that it is easy to assume old code is safe, even when it has not been considered for decades.

## 🧩 Niels Provos's Background

Provos co-created bcrypt, helped build Google Safe Browsing, and later led security at Stripe. He did not start out in computer science, choosing the University of Michigan for his PhD partly because it was close to Canada. At the time, the United States restricted the export of cryptography software, while code written in Canada could be shared globally. To bypass this, Provos and colleagues drove over the border, connected their laptops to University of Windsor lab computers, and wrote cryptographic code in Canada. The university eventually provided them with lab keys.

Even as an undergraduate, Provos identified weaknesses in password handling. He exploited a system called Yellow Pages, which allowed any student to log in to any computer on the network. By typing `ypcat passwd`, users could view the entire password database. Provos asked friends at German universities to run this command and email him the results to test his cracking capabilities.

## 💡 bcrypt and Modern Security

At the University of Michigan, Provos designed bcrypt with David Mazières. The password hashing algorithm is based on the idea that as computers get faster, hashing should be made slower to maintain security. Provos has noted that bcrypt remains in use "almost everywhere," despite being developed nearly three decades ago.

At Google, Provos worked on distributed denial-of-service protections. He identified a pattern he called "search worms," where attackers compromised web servers and used Google to search for more vulnerable targets. Observing that attackers coordinated via IRC, Provos created a bot that joined these channels to intercept new search queries and block them immediately.

## 🏛️ OpenBSD Community

OpenBSD developers held in-person gatherings, including a 1999 event in Calgary hosted at the home of OpenBSD founder Theo de Raadt. This gathering is rumored to be where the term "hackathon" was coined. Provos described the event as having laptops distributed across multiple rooms with loud music playing.

![figure](https://blog.github.com/images/categories/security.png)

![figure](https://blog.github.com/images/categories/open-source.png)

#Anthropic #OpenBSD #Security #NielsProvos #bcrypt

---

*Source: [Niels Provos on bcrypt, honeypots, AI agents, and imagining how things go wrong](https://blog.github.com/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/)*
