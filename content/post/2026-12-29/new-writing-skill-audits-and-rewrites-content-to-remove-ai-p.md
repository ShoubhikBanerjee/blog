---
title: "New writing skill audits and rewrites content to remove AI patterns"
slug: "new-writing-skill-audits-and-rewrites-content-to-remove-ai-patterns"
description: "A new writing skill for AI agents is designed to audit and rewrite content specifically to remove patterns that make writing read as AI-generated. The tool supports detect-only and edit-in-place..."
date: 2026-12-29T06:11:37+05:30
tags: [AIAgents, WritingTools, ContentQuality, LLMSkills, Editing]
categories: ["AI", "AI Agents", "Natural Language Processing", "Developer Tools", "Content Creation"]
image: "https://avatars.githubusercontent.com/u/120674402?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New writing skill audits and rewrites content to remove AI patterns

A new writing skill for AI agents is designed to audit and rewrite content specifically to remove patterns that make writing read as AI-generated. The tool supports detect-only and edit-in-place modes, along with voice profiles, and is compatible with Claude Code, Codex, OpenClaw, Hermes, and any other agentskills.io-compatible agent.

## 🔍 Overview

The primary function of the tool is to identify and correct AI-like writing structures within user-provided drafts. It is positioned as a practical skill for agents, focusing on writing quality rather than determining authorship.

*   Detects patterns common in AI-generated text.
*   Rewrites passages using only the facts supplied in the original draft.
*   Supports modes for flagging issues, editing files in place, or reviewing structure.
*   Rules and the bundled detector are calibrated for English, with independently maintained adaptations available for other languages.

## 🧩 How it works

When provided with a draft, the tool executes a multi-step process to improve the text:

1.  Finds patterns that make writing read as AI-generated, grading them by severity (P0, P1, P2).
2.  Rewrites the passages that require changes, strictly adhering to the facts in the draft.
3.  Reviews its own rewrite and performs one additional editing pass if necessary.
4.  Reports what was changed and identifies items left for the user to check.

For example, in a sample audit, the tool flagged a chatbot opener ("Certainly!"), promotional modifiers, inflated significance, roundabout verbs, vague attribution, and a generic conclusion. The resulting rewrite retained the factual core—such as funding amounts and product capabilities—while removing unsupported predictions and stylistic fluff. The verification step confirmed that one editing pass was sufficient for the prose-only demo.

## ⚙️ Key details

*   **Severity Grading:** Issues are categorized as P0, P1, or P2.
*   **Data Privacy:** Users can check drafts in a browser without installation; text remains in the browser, and exported reports contain only excerpts.
*   **Limitations:** The tool provides signals, not proof. Patterns flagged are more common in AI output but can also be produced by humans, particularly under deadline, in unfamiliar genres, or in a second language.
*   **Usage Restrictions:** Findings and scores should not be the sole basis for decisions regarding grading, academic integrity, hiring, publication, or attribution.

## 🚀 Availability

Installation is performed via a plugin or by cloning the repository into the agent's skills directory. The entry file, `SKILL.md`, must be kept with `references/patterns.md` so the catalog loads before auditing.

*   **Claude Code:** Clone the repository to `~/.claude/skills/avoid-ai-writing` and invoke with `/avoid-ai-writing <your text>`.
*   **Cowork:** Install via marketplace commands (`plugin marketplace add conorbronsdon/avoid-ai-writing` and `plugin install avoid-ai-writing@conorbronsdon-skills`).
*   **Documentation:** Full steps, including Windows commands and update instructions, are available in `docs/install.md`.

#AIAgents #WritingTools #ContentQuality #LLMSkills #Editing

---

*Source: [conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing)*
