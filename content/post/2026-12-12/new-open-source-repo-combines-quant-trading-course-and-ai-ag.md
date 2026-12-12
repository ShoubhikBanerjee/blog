---
title: "New open-source repo combines quant trading course and AI agent team"
slug: "new-open-source-repo-combines-quant-trading-course-and-ai-agent-team"
description: "A new open-source repository offers two distinct paths for users: a structured course to learn quantitative trading from scratch, or an immediate trading setup using a team of AI agents powered by..."
date: 2026-12-12T18:07:32+05:30
tags: [AI, QuantitativeTrading, OpenSource, GPT, FinancialTech]
categories: ["AI", "AI Agents", "Financial Technology", "Open Source", "Machine Learning"]
image: "https://avatars.githubusercontent.com/u/360441996?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New open-source repo combines quant trading course and AI agent team

A new open-source repository offers two distinct paths for users: a structured course to learn quantitative trading from scratch, or an immediate trading setup using a team of AI agents powered by GPT-6.3 Astra. The system is designed to work with both ChatGPT and Codex, providing a dual environment for education and active research.

## 🧩 How it works
The repository operates via a file named `AGENTS.md`, which allows Codex to read instructions and determine the user's intent. Upon initialization, the system asks whether the user wants to learn trading (Path A) or trade now with agents (Path B). 

- **Path A (Learning):** Utilizes a learning map, a 30-day plan, 44 strategies, 13 runnable backtests, and 100 ChatGPT prompts. In this mode, ChatGPT or Codex acts as a tutor, coder, and risk manager. There is no installation required; users can follow the map and press "Ask ChatGPT" buttons on any page.
- **Path B (Trading):** Sets up a team of AI agents that runs a hedge fund on paper only. GPT-6.3 Astra acts as the brain, writing the trade idea. Vibe-Trading backtests the idea, and a committee of agents argues bull versus bear perspectives. An Astra judge then determines the outcome: GO, GO SMALLER, or NO-GO. Each decision includes an entry point, stop loss, two targets, and position size.

## ⚙️ Key details
The trading desk is built on top of three proven open-source trading repos: Vibe-Trading, TradingAgents, and ai-hedge-fund. 

- **Risk Management:** Hard risk rules and 19 Jane Street-inspired rules written in plain Python are enforced. These rules can only cut a trade; they never loosen it.
- **Execution:** The system generates paper orders on Alpaca. Live trading remains off by default and must be manually enabled behind specific gates.
- **Codex Skills:** When running `codex` in the cloned folder, the tool gains built-in skills: `learn`, `explain`, `backtest`, `quiz`, `critique`, and `desk`.

## 🚀 Availability
The system can run using an `OPENAI_API_KEY` to access GPT-6.3 Astra through the API. Alternatively, it can run with no key on a user's ChatGPT plan via `codex login`. For Vibe-Trading backtests, the command `openai-tradingagents vibe-login` is used once. In this keyless scenario, Codex falls back to gpt-6.2-sol for backtesting, and the report names the model that executed the task.

## 💡 Why it matters
This development allows users to transition from theoretical education to practical research without financial risk. By default, the system operates on research and paper trading, ensuring that no real money is involved unless the user explicitly enables live trading.

#AI #QuantitativeTrading #OpenSource #GPT #FinancialTech

---

*Source: [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading)*
