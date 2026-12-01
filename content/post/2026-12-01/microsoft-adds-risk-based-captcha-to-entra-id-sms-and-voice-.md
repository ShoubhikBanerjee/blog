---
title: "Microsoft adds risk-based CAPTCHA to Entra ID SMS and voice MFA to block automated fraud"
slug: "microsoft-adds-risk-based-captcha-to-entra-id-sms-and-voice-mfa-to-block-automated-fraud"
description: "Microsoft is rolling out new Entra ID defenses to block automated fraud targeting accounts that use telephony-based multifactor authentication (MFA). Starting mid-November 2026, Microsoft Entra ID..."
date: 2026-12-01T18:07:19+05:30
tags: [Microsoft, EntraID, MFA, CAPTCHA, authentication, cybersecurity]
categories: ["AI", "Identity Management", "Security", "Authentication", "Cloud Services"]
image: "https://www.bleepstatic.com/content/hl-images/2026/11/25/Microsoft-headpic.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Microsoft adds risk-based CAPTCHA to Entra ID SMS and voice MFA to block automated fraud

## 🔍 Overview
Microsoft is rolling out new Entra ID defenses to block automated fraud targeting accounts that use telephony-based multifactor authentication (MFA). Starting mid-November 2026, Microsoft Entra ID will add risk-based CAPTCHA verification for SMS and voice MFA to prevent automated fraud.

## ⚙️ Key Details
- Users who use SMS or voice for MFA may be asked to complete a risk-based anti-bot verification step (CAPTCHA) before Microsoft sends an SMS verification code or initiates a verification call.
- This change affects Microsoft 365 customers using text messages or voice for Entra ID multifactor authentication and will trigger CAPTCHA alerts only for MFA attempts flagged as potential automated fraud.
- Microsoft warned that restrictive firewalls, proxies, or web filtering settings may prevent SMS or voice MFA if the verification experience cannot load.

## 🔧 Workarounds
To allow Arkose Labs authentication verification challenges to complete, administrators must allow outbound HTTPS traffic on TCP port 443 from user devices to required arkoselabs.com endpoints.

## 🚀 Availability
The CAPTCHA verification feature is scheduled to roll out starting mid-November 2026.

## 💡 Next Steps
## 📋 Migration Path
Two months ago, Microsoft reminded Entra ID admins to migrate users to phishing-resistant methods such as passkeys, QR code authentication, FIDO2 security keys, and other Entra ID-supported sign-in methods to avoid sign-in disruptions after SMS and voice authentication are retired in February 2027.

Admins with Authentication Policy Administrator, Global Reader, or Security Reader roles can find users with SMS or voice authentication with the Entra SMS/Voice Policy Scanner PowerShell script.

## ❌ Retirement Schedule
However, as Microsoft noted, the SMS and voice authentication retirement process applies only to Microsoft Entra ID workforce tenant authentication scenarios, not to Azure AD B2C or Microsoft Entra External ID customer identity scenarios.

Microsoft retired SMS first-factor sign-in for Microsoft Entra ID Free tenants in August because of increased phishing, fraud, and account compromise risks, and it no longer enables SMS sign-in for newly created tenants.

## 🔐 Passkey Progress
It also began rolling out passkey support for phishing-resistant passwordless authentication to Microsoft Entra-protected resources from Windows devices starting in late April, and made passkeys the default authentication experience for the Entra ID enterprise identity service in September.

## 📊 Authentication Methods
| Method | Status |
|--------|--------|
| SMS MFA | CAPTCHA verification added mid-November 2026; retirement planned for February 2027 |
| Voice MFA | CAPTCHA verification added mid-November 2026; retirement planned for February 2027 |
| Passkeys | Default authentication experience for Entra ID enterprise identity service |
| FIDO2 security keys | Available as phishing-resistant alternative |


#Microsoft #EntraID #MFA #CAPTCHA #authentication #cybersecurity

---

*Source: [Microsoft rolls out Entra ID MFA checks to block automated fraud](https://www.bleepingcomputer.com/news/microsoft/microsoft-entra-id-gets-mfa-anti-bot-checks-to-block-automated-fraud/)*
