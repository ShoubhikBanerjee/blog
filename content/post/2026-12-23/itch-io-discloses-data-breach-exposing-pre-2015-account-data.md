---
title: "itch.io Discloses Data Breach Exposing Pre-2015 Account Data and Source Code"
slug: "itch-io-discloses-data-breach-exposing-pre-2015-account-data-and-source-code"
description: "itch.io, an indie game marketplace created in 2013, disclosed a data breach after hackers stole information on accounts registered before April 2015 and website source code from an older server. The..."
date: 2026-12-23T22:07:08+05:30
tags: [itchio, DataBreach, Cybersecurity, IndieGaming, GamingSecurity]
categories: ["AI", "Cybersecurity", "Data Breaches", "Gaming Industry", "Information Security"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/23/itch-io.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# itch.io Discloses Data Breach Exposing Pre-2015 Account Data and Source Code

itch.io, an indie game marketplace created in 2013, disclosed a data breach after hackers stole information on accounts registered before April 2015 and website source code from an older server. The open digital storefront, which receives tens of millions of monthly visits, confirmed the incident in a statement published over the weekend.

## 📢 Official Statement

In a statement, itch.io founder and CEO Leaf Corcoran stated that the attackers did not steal account and purchase information after April 2015, and there is no evidence they accessed the current itch.io infrastructure or database. However, the threat actors used old access data to:
* Read profile, game list, and earnings information for a limited number of accounts.
* Access 10 accounts through old email verification links, though no account changes were made.
* Claim 575 old purchases through accounts they created.
* Read some customer and seller records stored by the payment processor.

## 🛡️ Exposed Data

The stolen database contained a wide range of account information, including usernames, email addresses, password hashes, and purchase history for people who made purchases without using an account. Data extracted from the 2015 database copy may also contain:
* Connection information including IP addresses for some accounts and purchases.
* Names, addresses, and partial payment card numbers.
* Seller information including sales and payout records, PayPal email addresses and, for a limited subset of sellers, the bank name and last four digits of a bank account number.
* Developer keys, including API keys and external keys (e.g., Steam keys) uploaded for buyers to claim.

## ⚙️ Response and Recommendations

itch.io noted that accounts in 2015 used a lower bcrypt work factor than recommended today, meaning a motivated attacker could potentially crack the hashes and obtain plain-text passwords. In response to the incident, the company:
* Canceled the exposed API keys, login links, and access tokens.
* Replaced old download links and keys.
* Disabled the old passwords for about 43,000 accounts.
* Notified affected developers regarding the reversed claims of 575 old purchases.

Users and developers who bought items or generated keys before April 2015 have been warned that attackers may use stolen information to send phishing emails. itch.io advises users to change older passwords and enable two-factor authentication. No details about the attackers have been disclosed, and no ransomware or extortion groups have claimed responsibility.

## 📈 Industry Context

This breach is the latest in a series of data disclosures by gaming companies since the start of the year. In October, Capcom confirmed hackers accessed personal information for over 11.7 million customers. One month later, SEGA disclosed a newsletter breach exposing 2.2 million email addresses, and Jagex reported that attackers stole email addresses, auth token information, and hashed passwords from RuneScape players. More recently, Konami said hackers breached servers containing Konami Style online store account data dating back to 2003.

#itch.io #DataBreach #Cybersecurity #IndieGaming #GamingSecurity

---

*Source: [Game marketplace itch.io discloses data breach affecting early users](https://www.bleepingcomputer.com/news/security/game-marketplace-itchio-discloses-data-breach-affecting-early-users/)*
