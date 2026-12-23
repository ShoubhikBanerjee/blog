---
title: "New OpenAI Agents SDK Customer Service Demo Released"
slug: "new-openai-agents-sdk-customer-service-demo-released"
description: "A new demo repository showcases a Customer Service interface built on the OpenAI Agents SDK, combining a Python backend with a Next.js UI for visualizing agent orchestration and providing a chat..."
date: 2026-12-23T12:07:02+05:30
tags: [OpenAI, AIagents, Python, Nextjs, ChatKit]
categories: ["AI", "AI Development", "Software Development", "Customer Service AI", "Agent Orchestration"]
image: "https://avatars.githubusercontent.com/u/14957082?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New OpenAI Agents SDK Customer Service Demo Released

A new demo repository showcases a Customer Service interface built on the OpenAI Agents SDK, combining a Python backend with a Next.js UI for visualizing agent orchestration and providing a chat interface.

## 🧩 How it works
The demo consists of two parts:

- A Python backend that handles agent orchestration logic using the Agents SDK customer service example
- A Next.js UI enabling visualization of the orchestration process and offering a chat interface using ChatKit

## ⚙️ Key details

- Uses ChatKit to provide a high-quality chat interface
- Makes real OpenAI API calls and uses fictional bookings from python-backend/airline/demo_data.py
- Keeps both servers private and uses only sample data
- Lacks user accounts or production authentication
- No thread ID alone grants access; each browser profile gets a one-hour session stored in memory by a single backend process
- SQLite file contains messages, runner events, and booking data

## 🚀 Availability

- Supports Node.js 26.x LTS with npm and Python 3.15.x only
- Recommends installing uv to manage Python and Node.js for the UI
- If using nvm, running nvm install from the repository root selects the version in .nvmrc
- Requires setting OpenAI API key via terminal, .env file, or npm run dev with --env-file option
- Access the UI at http://localhost:3000 (browser needs access to cdn.platform.openai.com for ChatKit script)
- Backend dev script starts on port 8000
- Verify backend is running by checking http://localhost:8000/health
- For direct API testing, call GET /chatkit/bootstrap first and send the session cookie with subsequent ChatKit requests

## 💡 Why it matters
The demo serves as an example for building customer service interfaces with the OpenAI Agents SDK, illustrating integration between backend orchestration and frontend chat visualization.

#OpenAI #AIagents #Python #Nextjs #ChatKit

---

*Source: [openai/openai-cs-agents-demo](https://github.com/openai/openai-cs-agents-demo)*
