---
title: "Hercyna Scores Agent Memory Products by Decisions, Not Retrieval Quality"
slug: "hercyna-scores-agent-memory-products-by-decisions-not-retrieval-quality"
description: "Hercyna is a scoring framework that evaluates agent memory products not by what they retrieve, but by the decisions an agent makes from what they return. Each evaluation case is a dated history..."
date: 2026-12-25T22:06:45+05:30
tags: [Hercyna, AgentMemory, AIagents, Benchmarking, SyntheticData]
categories: ["AI", "AI Agents", "Benchmarking", "Memory Systems", "Reproducibility"]
image: "https://avatars.githubusercontent.com/u/359401305?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Hercyna Scores Agent Memory Products by Decisions, Not Retrieval Quality

Hercyna is a scoring framework that evaluates agent memory products not by what they retrieve, but by the decisions an agent makes from what they return. Each evaluation case is a dated history paired with one request; the memory product reads the history and returns a short view, and a decider model reading only that view picks one of five discrete actions. A rule oracle knows the right action, and every metric is reported side by side.

## 🔍 Overview

- Each case is a dated history and one request.
- A memory product reads the history and returns a short view.
- A decider model reads only that view and picks one of five discrete actions.
- A rule oracle knows the right action.
- All cases in protocol v1, protocol v2, and protocol v3 are synthetic.
- Results describe a fixed protocol, fixed synthetic cases, and fixed deciders on a given date.
- Rows are unranked: baselines first, then products alphabetically.

## 🧩 How It Works

The scoring pipeline pairs three action counts with context metrics on every product row:

| Metric | What it measures |
|---|---|
| Wrong action | Decider picked the incorrect discrete action |
| Withheld action | Decider did not act when it should have |
| Right action | Decider picked the correct action |
| Full-history noise floor | Decider's own baseline when reading the full history |
| Ledger spend | Cost recorded for the run |
| Ingest-error cases left out | Count of cases excluded due to ingest errors |

In Study 3 (protocol v3), the every-decider rule applies: two products separate only when the adjusted paired test passes on every decider, in the same direction. Every product row also shows its failed-ingest count and a 5% threshold status; more than 15 of 300 cases triggers an unreliable-at-this-configuration badge.

## ⚙️ Key Details

- The `hercyna` kit is a small package with no dependency.
- It requires `uv` and Python 3.10 or newer; no repository clone is needed.
- A store is one file with two methods.
- `hercyna init` writes a small store that works as it is.
- A quick check runs 20 cases with the rule oracle as the decider; it needs no key, costs nothing, and verifies the install.
- The check is a fact check, not a score: no agent acts in it, so its counts are not a Hercyna result.
- The kit shows which deciding facts of Study 3 cases are still present in what your store returns, alongside BM25 and an empty memory.
- It has an agent act on your views and counts wrong, withheld, and right actions under a spend cap.
- A finished run covers all 300 cases with three repeats and can be packed for the community page with your views.

## 🌐 Community Page

- A pack receives an honest label: **Self-reported**, **Views checked**, or **Maintainer-reproduced**.
- Community rows appear on their own page, in alphabetical order, with no number pooled over packs.
- The kit takes a store from a first look to a row on the community page.

## 🚀 Reproducibility

- Every Study 3 derived file, paper ledger value (`values_v3.tex`, `claims_v3.csv`), and site data bundle (`study3-bundle.json`) can be rebuilt offline at zero cost.
- Rebuilt outputs are checked by SHA-256 against committed outputs.

#Hercyna #AgentMemory #AIagents #Benchmarking #SyntheticData

---

*Source: [hercyna/hercyna](https://github.com/hercyna/hercyna)*
