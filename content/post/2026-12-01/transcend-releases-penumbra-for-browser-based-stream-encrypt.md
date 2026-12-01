---
title: "Transcend Releases Penumbra for Browser-Based Stream Encryption and Decryption"
slug: "transcend-releases-penumbra-for-browser-based-stream-encryption-and-decryption"
description: "Transcend has released Penumbra, a library designed to encrypt and decrypt data within the browser using streams on background threads. The tool allows for the efficient decryption of remote..."
date: 2026-12-01T18:07:19+05:30
tags: [Cybersecurity, Encryption, WebDev, JavaScript, Privacy]
categories: ["AI", "Web Development", "Cybersecurity", "Software Tools"]
image: "https://avatars.githubusercontent.com/u/29957415?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Transcend Releases Penumbra for Browser-Based Stream Encryption and Decryption

Transcend has released Penumbra, a library designed to encrypt and decrypt data within the browser using streams on background threads. The tool allows for the efficient decryption of remote resources and provides options to display files in the DOM or download them using conflux.

## 🔍 Overview
Penumbra enables developers to handle encryption and decryption tasks without blocking the main thread. Key features include:
* Encrypting and decrypting any data type in the browser.
* Using streams on background threads for performance.
* Quick and efficient decryption of remote resources.
* File management options, including DOM display and downloads via conflux.

## ⚙️ Key Details
The library utilizes RemoteResource descriptors to specify how resources are requested and handled. These descriptors include several parameters:

| Parameter | Description |
| --- | --- |
| URL | The source to fetch the encrypted or unencrypted file from |
| mimetype | The mimetype of the resulting file |
| name | Underlying file name without the extension |
| Encryption params | Required parameters if the file is encrypted |
| Relative file path | Path used for zipping purposes |
| Fetch options | Configuration for the fetch request |
| Last modified | The date the file was last updated |
| Expected file size | The anticipated size of the file |

## 🧩 Technical Implementation
Developers can integrate the library using standard npm commands and imports. The API supports both the retrieval and encryption of files:

* **API Functions**: Use `penumbra.get(...resources: RemoteResource[])` to retrieve resources and `penumbra.encrypt(options: PenumbraEncryptionOptions, ...files: PenumbraFile[])` to secure files.
* **Saving**: Retrieved files can be processed using `penumbra.get(...files).then(penumbra.save)`.
* **Event Monitoring**: Progress can be tracked using the `penumbra-progress` and `penumbra-complete` event listeners.
* **Configuration**: Encryption keys can be provided as a Uint8Array or a base64-encoded string.

## 🚀 Availability
Penumbra is available for integration via npm and can be installed with the following command:
`npm install --save @transcend-io/penumbra`

#Cybersecurity #Encryption #WebDev #JavaScript #Privacy

---

*Source: [transcend-io/penumbra](https://github.com/transcend-io/penumbra)*
