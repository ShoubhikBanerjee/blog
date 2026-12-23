---
title: "Cloudflare Realtime STUN/TURN Services Strengthened Against UDP DoS"
slug: "cloudflare-realtime-stun-turn-services-strengthened-against-udp-dos"
description: "Cloudflare has updated its Realtime toolkit with eBPF‑based protection that drops high‑rate UDP traffic without adding latency, strengthening its STUN and TURN services."
date: 2026-12-23T18:08:20+05:30
tags: [Cloudflare, Realtime, STUN, TURN, eBPF]
categories: ["AI", "Networking", "Internet Infrastructure", "Real-Time Communications", "Security"]
image: "https://blog.cloudflare.com/_emdash/api/media/file/01MAFFRPR2K4WF7WW1R77VWVXS.png"
author: "Shoubhik Banerjee"
draft: false
---

# Cloudflare Realtime STUN/TURN Services Strengthened Against UDP DoS

Cloudflare has updated its Realtime toolkit with eBPF‑based protection that drops high‑rate UDP traffic without adding latency, strengthening its STUN and TURN services.

## 🔍 Overview
"Cloudflare Realtime is a toolkit that lets developers build highly performant, worldwide real‑time products."

## 🧩 How it works
- "Real‑time streaming involves ingesting and forwarding a really high throughput of traffic with as little latency as possible and most often uses UDP as its first‑class citizen transport protocol."
- "Common uses for it are video conferencing, video game networking, or cloud gaming (my favorite demo is our cloud gaming one)."
- Users connect to the nearest point of presence from among Cloudflare’s data centers in more than 335 cities around the world.
- Media segments travel between them over Cloudflare's backbone, not the public Internet.
- Average time to first byte is 4.2 ms between two peers, according to iceperf.com.

## ⚙️ Key details
| Service | Endpoint | Authentication | Role |
|---|---|---|---|
| STUN | stun.cloudflare.com | None (open to anyone) | Returns source IP address and port observed by the server |
| TURN | turn.cloudflare.com | Required | Relays data when direct peer connection fails |

- "The first is stun.cloudflare.com, which is open to anyone on the Internet, and tells you the source IP address and port observed by the STUN server."
- "If another peer can’t reach it, we provide a second service, turn.cloudflare.com, that relays data from one peer to the other."
- "TURN is also reachable worldwide, but requires authentication."
- "TURN requires clients to authenticate, but its main purpose is to make communication possible when a direct connection between peers fails."
- "TURN servers act as relays, so peers do not need to connect to each other directly."
- "Instead, they send traffic to a reachable TURN server, which forwards the packets to the other peer."
- "To use a TURN server, a client sends an Allocate request."
- "If the request succeeds, the server reserves an allocation: a relayed transport address (a public IP address and port) on the server that is leased to the client for a limited time."
- "When this relayed path is used, all traffic between the two peers, including media packets, goes through the TURN server, which forwards it to the other peer."
- "TURN servers must also be publicly reachable, which is why Cloudflare provides the public endpoint turn.cloudflare.com."
- "Cloudflare’s TURN service reached general availability in 2024 and has been battle‑tested in production for a few years now."
- "Today, this service relays traffic for many millions of concurrent gaming, video conferencing, and telephony users."

## 🚀 Availability
- STUN server can be used by anyone, without authentication, as a public service like our 1.1.1.1 DNS resolver.
- TURN service is generally available since 2024 and serves millions of concurrent users.

## 💡 Why it matters
- "Building a protection suitable for real‑time products is challenging, since it must not introduce any latency for users."
- "To protect them, we built a network filter that drops traffic from very high‑rate sources without adding any latency to other users relying on these services."
- The filter uses eBPF, described as "a powerful Linux technology," to mitigate UDP DoS attacks while preserving low‑latency performance.

![figure](https://blog.cloudflare.com/images/placeholder__cloudflare.png)

#Cloudflare #Realtime #STUN #TURN #eBPF

---

*Source: [How we built UDP flood protection for Cloudflare Realtime](https://blog.cloudflare.com/dos-protection-stun-turn/)*
