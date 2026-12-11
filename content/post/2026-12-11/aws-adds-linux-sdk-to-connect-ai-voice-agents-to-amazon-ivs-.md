---
title: "AWS adds Linux SDK to connect AI voice agents to Amazon IVS Real-Time Streaming"
slug: "aws-adds-linux-sdk-to-connect-ai-voice-agents-to-amazon-ivs-real-time-streaming"
description: "Amazon has released the Amazon IVS Broadcast SDK for Linux, enabling server-side voice agents to join real-time WebRTC sessions via Amazon Interactive Video Service (Amazon IVS). This development..."
date: 2026-12-11T18:15:43+05:30
tags: [AWS, VoiceAI, WebRTC, AmazonIVS, AmazonNova, RealTimeStreaming]
categories: ["AI", "AI Agents", "Cloud Infrastructure", "Voice Technology", "Real-Time Communication"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/09/ML-22251-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# AWS adds Linux SDK to connect AI voice agents to Amazon IVS Real-Time Streaming

Amazon has released the Amazon IVS Broadcast SDK for Linux, enabling server-side voice agents to join real-time WebRTC sessions via Amazon Interactive Video Service (Amazon IVS). This development allows developers to build conversational voice agents using Amazon Nova 2.5 Sonic and connect them to web applications with latency as low as 80 milliseconds.

## 🔍 Overview
- **Core Development**: Release of the Amazon IVS Broadcast SDK for Linux.
- **Primary Use Case**: Enabling server-side voice agents to join WebRTC sessions alongside users.
- **Integration Example**: Connecting Amazon Nova 2.5 Sonic to web applications via Amazon IVS.
- **Architecture**: A sample implementation consists of two parts:
  - A web application.
  - A Go service that bridges Amazon IVS and Nova 2.5 Sonic.

## ⚙️ How it works
- **Protocol Choice**: WebRTC is preferred over WebSockets for real-time voice communication due to its handling of network conditions.
- **Audio Delivery Mechanism**:
  - **WebSocket (TCP)**: Delivers bytes in order. If a packet is lost, TCP holds back subsequent data until the lost packet is resent, causing a stall equal to at least one full network round trip.
  - **WebRTC (UDP)**: Each packet plays when due. If a packet is lost, the receiver fills the gap, resulting in a brief blip instead of a pause.
- **WebRTC Features**:
  - Built-in jitter buffer smooths uneven data arrival.
  - Connection adapts bit rate as network conditions change.
  - Supports real-time latency by default.
- **Managed Infrastructure**: Amazon IVS Real-Time Streaming manages the WebRTC infrastructure. Developers create a stage with a single API call, and Amazon IVS handles the media plane without requiring deployment, patching, or scaling of media infrastructure.
- **Global Network**: Amazon IVS ingests audio near participants and carries it over the AWS global network, built on the same infrastructure that powers Twitch.
- **Agent Connectivity**: 
  - Users join via Amazon IVS broadcast SDKs for web, Android, and iOS.
  - The agent server joins the same stage using the Linux broadcast SDK.
- **Sample Workflow**: The Go service receives user audio, streams it to Nova 2.5 Sonic, and publishes the agent’s spoken reply back to the user.

## 🧩 Key details
- **Scalability & Monitoring**:
  - Supports multiple participants, allowing human agents or supervisors to join conversations later.
  - Built-in recording saves conversations directly to Amazon Simple Storage Service (Amazon S3).
  - Stage metrics are sent to Amazon CloudWatch.
  - Participant and stage events are sent to Amazon EventBridge to trigger follow-up workflows.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/09/ML-22251-1-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/09/ML-22251-2-1.jpg)

#AWS #VoiceAI #WebRTC #AmazonIVS #AmazonNova #RealTimeStreaming

---

*Source: [Build conversational voice agents on WebRTC with Amazon IVS | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/build-conversational-voice-agents-on-webrtc-with-amazon-ivs/)*
