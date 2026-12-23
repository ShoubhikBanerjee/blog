---
title: "Kubernetes v1.38 allows pulling seccomp profiles from OCI registries"
slug: "kubernetes-v1-38-allows-pulling-seccomp-profiles-from-oci-registries"
description: "Kubernetes v1.38 introduces the ability for a Pod to pull its seccomp profile from an OCI registry, similar to how it pulls container images. This development allows for versioned, signed, and..."
date: 2026-12-23T18:08:20+05:30
tags: [Kubernetes, seccomp, OCI, CRIO, containerd, Security]
categories: ["AI", "Cloud Computing", "Kubernetes", "Security", "DevOps"]
author: "Shoubhik Banerjee"
draft: false
---

# Kubernetes v1.38 allows pulling seccomp profiles from OCI registries

Kubernetes v1.38 introduces the ability for a Pod to pull its seccomp profile from an OCI registry, similar to how it pulls container images. This development allows for versioned, signed, and mirrored security profiles that are pulled using the same credentials as application images.

## 🧩 How it works
With the alpha SecurityProfileOCI feature gate enabled, users set the `type` of the `seccompProfile` to `OCI` and point `oci.ref` at a profile published to a registry. The `oci.ref` field must name the registry and be pinned by a `sha256`, `sha384`, or `sha512` digest; the API server rejects tags and references without a registry. Before creating the Pod sandbox, the kubelet asks the container runtime to pull referenced profiles through a new CRI call, `PullSecurityProfile`, using the same credentials as image pulls (image pull secrets, the service account, and credential provider plugins).

Profile pulls use their own queue with the image puller's parallel-pull limit, ensuring checks for existing profiles do not wait behind large image downloads. Once a Pod starts, the kubelet pulls a container's profile again right before creating the container, such as on a restart.

## ⚙️ Key details
The container runtime merges the pulled profile with a base profile on the node. This merge happens by intersection: an operation is allowed only if both profiles allow it. The base profile is the runtime's default seccomp profile or a baseline configured by the node administrator. The `oci.baseProfile` field can be set to a `Localhost` profile on the node to replace the default, or to `RuntimeDefault` to select the default explicitly. 

- **Merging:** CRI-O uses the `security-profiles-merger` library for merging, which other runtimes can use to ensure consistent effective profiles. CRI-O logs a `SecurityProfileMergeConstrained` warning naming what the base removed from the pulled profile.
- **Cleanup:** The kubelet removes pulled profiles that no Pod on the node has referenced for longer than the `imageMaximumGCAge` configuration. A default of zero turns this cleanup off.
- **Events and Metrics:** The kubelet records a `SecurityProfilePulled` event when it fetches a profile. The `kubelet_security_profile_pull_duration_seconds` histogram, labeled by whether the runtime served the profile from its store and the result, tracks feature usage and pull failures.

## 🚀 Availability
- **CRI-O:** Supports the feature starting with v1.38.
- **containerd:** Support is in progress.
- **Operator:** The Security Profiles Operator publishes test profiles on `registry.k8s.io`.

## 💡 Why it matters
A `Localhost` seccomp profile previously had to exist as a file on every node that might run the Pod. Registries solve this problem by allowing profiles to sit next to application images. Because the reference is pinned by digest, the Pod spec names exactly one profile, which changes only when the reference is changed. Profiles can be made stricter but never looser through this mechanism.

| Condition | Behavior |
| :--- | :--- |
| Pull fails | The Pod stays Pending with a `SecurityProfilePullFailed` event; the kubelet retries with backoff. |
| Runtime rejects artifact (not a seccomp profile, too large, invalid content) | Retrying does not help; the Pod fails with the reason `SecurityProfileRejected`. |
| Node lacks runtime support | The v1.38 kubelet rejects the Pod with the reason `SecurityProfileOCIUnsupported`. |
| Feature gate off on kubelet | The v1.38 kubelet rejects the Pod with the reason `PodFeatureUnsupported`. |

A node declares the `SecurityProfileOCI` feature through Node Declared Features only when the feature gate is enabled on its kubelet and its container runtime reports support. The scheduler places Pods that use `type: OCI` only on such nodes.

#Kubernetes #seccomp #OCI #CRI-O #containerd #Security

---

*Source: [Kubernetes v1.38: Seccomp profiles from OCI registries (alpha)](https://kubernetes.io/blog/2026/12/22/kubernetes-v1-38-seccomp-profiles-from-oci-registries-alpha/)*
