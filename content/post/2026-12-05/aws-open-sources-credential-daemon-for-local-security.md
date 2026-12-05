---
title: "AWS Open-Sources Credential Daemon for Local Security"
slug: "aws-open-sources-credential-daemon-for-local-security"
description: "AWS is announcing the open source release of AWS Credential Daemon (credsd). This release brings hardware-backed local credential custody to the AWS CLI, local AI coding agents, and Strands Box."
date: 2026-12-05T18:06:40+05:30
tags: [A, W, S, S, e, c, u, r, i, t, y, A, I, A, g, e, n, t, s, C, r, e, d, e, n, t, i, a, l, M, a, n, a, g, e, m, e, n, t, L, o, c, a, l, D, e, v]
categories: ["AI", "D", "e", "v", "e", "l", "o", "p", "e", "r", "T", "o", "o", "l", "s", ",", "S", "e", "c", "u", "r", "i", "t", "y", ",", "A", "I", "A", "g", "e", "n", "t", "s", ",", "C", "l", "o", "u", "d", "I", "n", "f", "r", "a", "s", "t", "r", "u", "c", "t", "u", "r", "e"]
image: "https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/04/hardware-security.jpeg"
author: "Shoubhik Banerjee"
draft: false
---

# AWS Open-Sources Credential Daemon for Local Security

AWS is announcing the open source release of AWS Credential Daemon (credsd). This release brings hardware-backed local credential custody to the AWS CLI, local AI coding agents, and Strands Box.

## 🔍 Overview
Historically, the AWS CLI and SDKs wrote static access keys, SSO tokens, and session caches to plaintext files in `~/.aws/`. AWS Credential Daemon (credsd) addresses this by moving these secrets off the disk entirely.

## 🛡️ Security Improvements
 credsd utilizes secure hardware to secure credentials, mitigating the risks associated with plaintext files:

*   **Encryption at Rest:** Long-lived refresh tokens, signing keys, and static IAM access keys are encrypted at rest under a key held by the machine's secure hardware or keychain.
*   **Session Vending:** The daemon vends short-lived credentials on demand rather than returning long-term credentials.
*   **Audit Tracing:** Every credential request is recorded locally with the kernel-reported uid, process ID, and executable path of the caller.
*   **No Access Decision at Use:** When paired with Strands Box, AI agents can reach APIs from a sandboxed environment without the credential being placed in the agent's environment.

## 🧩 How It Works for Local Tools and Agents
Local AI agents running on a laptop inherit the full permissions of the user account (uid). This architecture presents specific vulnerabilities:

*   Agents automatically inherit extended sign-in sessions, which can be configured up to 90 days for individual IAM users and roles.
*   Agents inherit reusable credentials carrying a developer’s full permissions.
*   Because agents hold direct access, an external attacker can trick them into misusing permissions or leaking credentials directly from disk.
*   A single leaked or copied file from `~/.aws/` previously provided attackers persistent cloud access they could replay.

To resolve this, credsd is designed to work with execution sandboxes. This allows tools to reach AWS and third-party APIs securely without the credential ever touching the agent's environment.

## ⚙️ Configuration and Availability
 credsd is available in preview for the AWS CLI and Strands Box.

*   **Installation:** To set it up, update the AWS CLI to the latest version that supports the credential daemon and run `aws configure credential-daemon install`. On Linux, this command installs `aws-credential-daemon` as a system service using `sudo`.
*   **Migration:** When the CLI detects credsd, it will ask once whether to let the daemon seal the session. This decision is saved to the profile configuration in `~/.aws/config` and removes plaintext session files from `~/.aws/login/cache/`.
*   **Usage:** The CLI detects credsd and prompts to move profiles into the daemon. The daemon refreshes sessions in the background and handles credential requests.

![figure](https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2026/12/04/figure1.png)

#A #W #S #, # #S #e #c #u #r #i #t #y #, # #A #I # #A #g #e #n #t #s #, # #C #r #e #d #e #n #t #i #a #l # #M #a #n #a #g #e #m #e #n #t #, # #L #o #c #a #l #D #e #v

---

*Source: [Introducing AWS Credential Daemon | Amazon Web Services](https://aws.amazon.com/blogs/security/introducing-aws-credential-daemon/)*
