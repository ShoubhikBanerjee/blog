---
title: "Google Authenticator crashes on iOS 27, locking users out of 2FA"
slug: "google-authenticator-crashes-on-ios-27-locking-users-out-of-2fa"
description: "A new Google Authenticator update released today is causing the app to crash immediately upon launch on iPhones running iOS 27, preventing users from accessing their two-factor authentication (2FA)..."
date: 2026-12-01T18:07:19+05:30
tags: [GoogleAuthenticator, iOS27, TwoFactorAuthentication, AppCrash, Security, BleepingComputer]
categories: ["AI", "Cybersecurity", "Mobile Software", "Cloud Services", "User Accounts"]
image: "https://www.bleepstatic.com/content/hl-images/2024/07/31/google-authenticator.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Google Authenticator crashes on iOS 27, locking users out of 2FA

A new Google Authenticator update released today is causing the app to crash immediately upon launch on iPhones running iOS 27, preventing users from accessing their two-factor authentication (2FA) codes and locking some out of their online accounts.

## 🔍 Overview

The issues began after Google released Authenticator version 5.2.2 on the Apple App Store today. Users report that the app briefly displays its logo before crashing back to the iPhone's home screen. BleepingComputer confirmed that the updated app launched normally on an iPhone running iOS 26 but began crashing immediately after the device was upgraded to iOS 27.

## ⚙️ Key Details

*   Users report experiencing crashes across various iPhone models running iOS 27.0, iOS 27.2.1, and the iOS 27.3 beta.
*   Restarting devices, offloading and reinstalling the app, and attempting to launch it offline have not fixed the issue.
*   Over 300 users reported the same issue in one of the Google support topics.
*   A user who analyzed an iOS crash report said it appeared to be a possible compatibility issue with Apple's UIScene lifecycle requirements, though Google has not confirmed the cause.
*   Affected users may need to use previously saved backup codes, different authentication methods, or another device with access to their 2FA codes to sign in.
*   Those who have not yet installed Google Authenticator 5.2.2 should hold off on updating until the issue is resolved.
*   Users having the issue should avoid deleting the app, as doing so could result in the loss of locally stored and unsynced 2FA codes.

## 💡 Why It Matters

The crashes are disruptive because Google Authenticator is used to generate two-factor authentication codes required to sign in to online accounts, corporate applications, and other services. Without access to these codes, users without alternative authentication methods cannot sign in to their accounts. The issue is particularly concerning for those who store their authentication codes locally on their devices rather than syncing them to their Google accounts; one affected user reported having approximately 50 unsynced authentication codes that they can no longer access or export.

> "I am a business owner, and I can no longer access several important business accounts and servers because my two-factor authentication codes are inaccessible," one user wrote in Google's support forums. "This is not a minor inconvenience. It is seriously affecting my business operations."

#GoogleAuthenticator #iOS27 #TwoFactorAuthentication #AppCrash #Security #BleepingComputer

---

*Source: [New Google Authenticator update locks iOS 27 users out of accounts](https://www.bleepingcomputer.com/news/security/google-authenticator-app-crashes-on-ios-blocks-access-to-2fa-codes/)*
