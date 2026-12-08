---
title: "Hugging Face SSH Host Key Rotation with Post-Quantum Security"
slug: "hugging-face-ssh-host-key-rotation-with-post-quantum-security"
description: "Hugging Face will rotate the SSH host keys for its Git, Spaces, and Jobs services on Wednesday, December 9, 2026, at 09:00 UTC. This update introduces new security features, including post-quantum..."
date: 2026-12-08T22:07:57+05:30
tags: [HuggingFace, PostQuantum, SSH, GitSecurity, KeyRotation]
categories: ["AI", "Cybersecurity", "DevOps", "Cloud Infrastructure", "Developer Tools"]
image: "https://huggingface.co/blog/assets/ssh-post-quantum/thumbnail.png"
author: "Shoubhik Banerjee"
draft: false
---

# Hugging Face SSH Host Key Rotation with Post-Quantum Security

Hugging Face will rotate the SSH host keys for its Git, Spaces, and Jobs services on Wednesday, December 9, 2026, at 09:00 UTC. This update introduces new security features, including post-quantum key exchange and hybrid post-quantum host keys.

## 🔍 Overview
The rotation affects SSH connections to the following Hugging Face services:
- **hf.co**: Used for Git over SSH operations.
- **ssh.hf.space**: Used for Spaces.
- **ssh.hf.jobs**: Used for Jobs.

HTTPS access and tokens remain unaffected by this change. Additionally, the servers will no longer accept RSA signatures with SHA-1 (ssh-rsa) and DSA (ssh-dss) keys.

## ⚙️ Key Details
Users should be aware of the following specific changes to the SSH environment:
- **Post-Quantum Key Exchange**: The servers offer the hybrid post-quantum key exchange `mlkem768x25519-sha256`, which has been live since December 3, 2026.
- **Post-Quantum Host Keys**: Each new set of host keys includes a post-quantum host key. The servers will present these new keys starting December 9, 2026, at 09:00 UTC.
- **Client Requirements**: 
  - RSA keys of any size continue to work for OpenSSH clients version 7.2 (2016) and newer, which sign with SHA-2 (rsa-sha2-256 or rsa-sha2-512).
  - Ed25519 and ECDSA keys continue to work.
  - Older clients or libraries that always sign with SHA-1 are affected and will not work.
  - Users can optionally add `ssh-mldsa44-ed25519` keys in their SSH key settings, which has been available since December 7, 2026.

## 🧩 How it works
To ensure continuity during the cutover, users need to manage their `known_hosts` files carefully:
- **Warning Message**: After the rotation, the next `git pull`, `git push`, or SSH connection will stop with a warning: "REMOTE HOST IDENTIFICATION HAS CHANGED!" if the new keys are not present.
- **Migration Strategy**: Users should add the new `known_hosts` lines next to the old ones *before* the rotation. SSH accepts a key if it matches any line, which allows connections to work through the cutover period (which takes a few minutes) where servers may still present old keys.
- **Cleanup**: After the rotation, users should remove the old `known_hosts` lines.
- **Caution**: Using `ssh-keygen -R <host>` will remove all lines for that host, including the new ones; users should edit the file manually or re-add lines after running the command.
- **CI Environments**: Keep `StrictHostKeyChecking=yes` in CI. Do not use `ssh-keyscan` to populate `known_hosts` because its output is not authenticated. Note that Hugging Face servers do not support OpenSSH's `UpdateHostKeys` extension, so clients will not automatically pick up the new keys.

## 💡 Why it matters
This update strengthens security by adopting post-quantum cryptography for key exchange and host authentication. It also improves security by phasing out vulnerable signature algorithms like SHA-1 RSA and DSA. Users relying on very old SSH clients or specific legacy key types may need to update their setups or replace keys with Ed25519 to maintain access.

*No candidate figures were provided in the source material, so no images are included in this post.*

#HuggingFace #PostQuantum #SSH #GitSecurity #KeyRotation

---

*Source: [Post-quantum SSH on the Hub](https://huggingface.co/blog/ssh-post-quantum)*
