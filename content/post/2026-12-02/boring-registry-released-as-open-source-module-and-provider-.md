---
title: "Boring-registry Released as Open Source Module and Provider Registry"
slug: "boring-registry-released-as-open-source-module-and-provider-registry"
description: "Boring-registry is a new simple open source module and provider registry compatible with Terraform and OpenTofu."
date: 2026-12-02T22:12:35+05:30
tags: [Terraform, OpenTofu, DevOps, OpenSource]
categories: ["AI", "Infrastructure", "Software Development", "DevOps"]
image: "https://avatars.githubusercontent.com/u/153557531?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Boring-registry Released as Open Source Module and Provider Registry

Boring-registry is a new simple open source module and provider registry compatible with Terraform and OpenTofu.

## 🔍 Overview

With boring-registry, users can upload and distribute their own modules and providers as an alternative to publishing them on HashiCorp's public Terraform Registry.

## 🧩 How it works

The project supports multiple protocols and features to work natively with Terraform and OpenTofu:

- Module Registry Protocol
- Provider Registry Protocol
- Provider Network Mirror Protocol
- Module Registry
- Provider Registry
- Network mirror for providers
- Pull-through mirror for providers

## ⚙️ Key details

- Object storage support: S3, GCS, Azure Blob Storage, and S3 compatible storage (MinIO, Garage, SeaweedFS, among others)
- Authorization support: OIDC and static API token authorization
- Testing: Unit tests run via `go test ./...`, and integration tests can be included using `go test ./... --tags=integration`

## 🚀 Availability

- Boring-registry can be installed in various ways, including a container image and installation with Helm on Kubernetes.

#Terraform #OpenTofu #DevOps #OpenSource

---

*Source: [boring-registry/boring-registry](https://github.com/boring-registry/boring-registry)*
