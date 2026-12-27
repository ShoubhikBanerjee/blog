---
title: "Milvus Helm Chart Updates Introduce Pulsar v3 and Upgrade Requirements"
slug: "milvus-helm-chart-updates-introduce-pulsar-v3-and-upgrade-requirements"
description: "The Milvus Helm chart has undergone updates that introduce new dependencies for Pulsar v3 and adjust upgrade paths for users migrating to version 4.2.21 and later. These changes affect backward..."
date: 2026-12-27T18:07:43+05:30
tags: [Milvus, Helm, Kubernetes, VectorDatabase, DevOps]
categories: ["AI", "DevOps", "Vector Databases", "Cloud Infrastructure", "Software Engineering"]
image: "https://avatars.githubusercontent.com/u/18416694?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Milvus Helm Chart Updates Introduce Pulsar v3 and Upgrade Requirements

The Milvus Helm chart has undergone updates that introduce new dependencies for Pulsar v3 and adjust upgrade paths for users migrating to version 4.2.21 and later. These changes affect backward compatibility and require specific configurations to prevent known issues during the upgrade process.

## 🧩 Key Updates and Dependencies

*   Starting with version 4.2.21, the Milvus Helm chart introduced the `pulsar-v3.x` chart as a dependency.
*   For backward compatibility, users are required to upgrade their Helm installation to version 3.14 or later.
*   When using `helm upgrade`, users must include the `--reset-then-reuse-values` option.
*   As of version 4.2.0, the Milvus Helm chart no longer supports Milvus v2.3.x. To deploy Milvus v2.3.x via Helm, users must use chart versions prior to 4.2.0, such as 4.1.36.
*   The master branch of the repository is designated for the development of Milvus v2.x, while Milvus v1.x is maintained on branch 1.1.

## ⚙️ Upgrade Considerations and Configuration

*   Users utilizing Pulsar 2 are advised to avoid upgrading to versions 4.2.21 through 4.2.29 due to known issues.
*   Version 4.2.30 or later is recommended for upgrades.
*   Users must explicitly configure settings by adding `--set pulsar.enabled=true,pulsarv3.enabled=false` during the upgrade, or set these parameters in their values file.
*   System requirements for the chart include Kubernetes >= 1.20.0 and Helm >= 3.14.0.

## 🚀 Chart Publishing Process

The publishing of the Milvus Helm chart is managed through the official GitHub repository using automated actions.

*   Changes to an existing chart that do not alter its version will not be published to the charts repository.
*   When a commit to the master branch includes a new version of a chart, a GitHub action packages the chart and makes it available on the charts repository.
*   For every commit to master, a GitHub action compares the chart versions in the `charts` folder on the master branch against the published versions in the `index.yaml` file on the `gh-pages` branch.
*   If a version in the folder is not present in `index.yaml`, the action creates a release containing the packaged chart and updates `index.yaml` on the `charts` repository.
*   The `index.yaml` file lists all available charts and their versions and is accessible at `zilliztech.github.io/milvus-helm/index.yaml`.
*   Package references in `index.yaml` link to download URLs provided by the GitHub repository release files.

#Milvus #Helm #Kubernetes #VectorDatabase #DevOps

---

*Source: [zilliztech/milvus-helm](https://github.com/zilliztech/milvus-helm)*
