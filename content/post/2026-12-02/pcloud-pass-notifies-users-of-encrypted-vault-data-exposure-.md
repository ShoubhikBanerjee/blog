---
title: "pCloud Pass Notifies Users of Encrypted Vault Data Exposure in Cyberattack"
slug: "pcloud-pass-notifies-users-of-encrypted-vault-data-exposure-in-cyberattack"
description: "pCloud Pass has notified users that encrypted copies of their vault data were exposed during a recently disclosed cyberattack that occurred on Friday, November 27, 2026."
date: 2026-12-02T22:12:35+05:30
tags: [pCloud, Cybersecurity, PasswordManager, DataBreach]
categories: ["AI", "Cybersecurity", "Cloud Storage", "Privacy"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/02/pcloud.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# pCloud Pass Notifies Users of Encrypted Vault Data Exposure in Cyberattack

pCloud Pass has notified users that encrypted copies of their vault data were exposed during a recently disclosed cyberattack that occurred on Friday, November 27, 2026.

## 🔍 Overview
- pCloud initially disclosed on November 27 that email addresses of a small number of users were exposed in a cyberattack.
- In a new notification, pCloud confirmed that attackers gained access to pCloud Pass systems and exposed email addresses alongside "fully encrypted" copies of pCloud Pass data.
- The company detected and stopped the incident within hours on the same day.
- The Swiss-based cloud storage service noted that the incident was limited to its password manager.

## ⚙️ Key details
- Attackers could see account email addresses (readable) and fully encrypted copies of pCloud Pass data (unreadable).
- The attacker also tried to log into users' accounts, triggering two-factor authentication (2FA) alerts.
- Data stored in pCloud Pass, including passwords, notes, and sensitive information, is encrypted client-side using a master password that the company does not receive or store.
- pCloud signed out all active sessions, fixed the vulnerability, launched an investigation, and notified relevant authorities.
- Multiple users reported difficulty logging back in due to a surge in SMS verification codes overwhelming the systems, which pCloud stated should now be arriving normally again.

## 💡 Why it matters
- As long as master passwords are not exposed elsewhere or easy to crack, the accessed encrypted vault copies should remain unreadable.
- In 2022, an attacker stole encrypted LastPass vaults, cracked master passwords offline unhindered by login limits or 2FA defenses, and decrypted a number of vaults to steal cryptocurrency.
- Users are advised to change reused master passwords, rotate passwords for critical accounts and services, and increase protection by enabling two-factor authentication.

#pCloud #Cybersecurity #PasswordManager #DataBreach

---

*Source: [pCloud confirms hackers accessed encrypted password vaults](https://www.bleepingcomputer.com/news/security/pcloud-confirms-hackers-accessed-encrypted-password-vaults/)*
