---
title: "Two AI studies: coding agent rule evaluation and COHERE robot self-improvement system"
slug: "two-ai-studies-coding-agent-rule-evaluation-and-cohere-robot-self-improvement-system"
description: "Researchers reported results from two preregistered studies evaluating post-incident rules for coding agents, and separately presented COHERE, a system enabling robot-use agents to self-improve..."
date: 2026-12-18T22:09:11+05:30
tags: [AIagents, CodingAgents, Robotics, SelfImprovement, Evaluation, COHERE]
categories: ["AI", "Machine Learning", "AI Agents", "Robotics", "Software Engineering"]
author: "Shoubhik Banerjee"
draft: false
---

# Two AI studies: coding agent rule evaluation and COHERE robot self-improvement system

Researchers reported results from two preregistered studies evaluating post-incident rules for coding agents, and separately presented COHERE, a system enabling robot-use agents to self-improve through asynchronous skill distillation across embodiments.

## 🔍 Overview
Two distinct AI developments are documented in the evidence. The first evaluates whether rules derived from coding agent mistakes generalize beyond the incidents that prompted them. The second introduces COHERE, an architecture that separates planning, execution, reset, and reflection to allow robots to continually improve without retraining.

## 🧩 Coding agent rule evaluation
### Study design
- Framework synthesised after two preregistered studies (OSF 5grnt, bc5fd); the framework itself was not preregistered.
- Four rules, each from a logged agent mistake in one software project, yielded twelve tasks: per rule, the incident task and two held-out incidents sealed before rule-writing.
- The second study, registered knowing the first's results, reran the sealed design on a new machine.
- After screening, only the OpenAI agent entered the primary comparison: one incident task against one less similar held-out task.

### Transfer results
- On the incident task, violations fell with the rule (6 of 6 runs to 0 of 6; 5 of 6 to 0 of 6).
- On the held-out task, violations stayed at 6 of 6.
- Checking a rule only on the incident task can overstate its effect (observed twice, on the same rule and task pair; one vendor; not separating similarity from difficulty).

### Compliance and primary hypothesis
- The registered primary hypothesis H1 (on correct runs) was not established in either study: no compared run was test-passing and violation-free ("confounded with task solvability").
- The Claude agent showed no judge-detected violation at screening and did not qualify.

### Judge reliability
- The judge matched a human reviewer on audited OpenAI runs (kappa = 1.0; 12 and 13 runs).
- Claude's kappa was not estimable.
- In a preregistered kernel-trace audit, six judge-kernel discrepancies (unresolved; a description, not a miss-rate estimate) were observed among 89 judgeable Claude runs the judge rated compliant; neither registered trace measurement was established.

## 🧩 How COHERE works
- Robot-use agents (RUAs) control robots by building and refining programmatic tools and distilling skills from experience, offering a path to continual self-improvement without retraining.
- Four bottlenecks in real-world self-evolution: manual scene resets, a single agent overloaded with planning and execution, inference latency that stalls the robot, and synchronous reflection that pauses execution while relying on the acting agent's limited memory.
- COHERE introduces an Executor and a Resetter, each with a dedicated planner as System 2, issuing anonymized subgoals to a shared System 1 agent on a pipelined, low-latency runtime.
- Operating through the same System 1, the Resetter arranges scenes, removing human resets while turning restoration into practice.
- Reflection is separated from manipulation through an asynchronous Writer-Reviewer loop in the background.
- By analyzing full episode traces beyond what any acting agent retains in memory, dedicated agents systematically identify recurring failure modes and inefficiencies to produce targeted, validated skills and composite tools.
- By separating manipulation strategies from embodiment-specific control, COHERE allows robots with different arm designs to share and build on one another's experience.

## ⚙️ Key details
| Aspect | Detail |
|--------|--------|
| Robots operated | Five |
| Total robot-hours | Over 200 |
| Episodes completed | 311 |
| Human interventions | Zero |
| Skills evolved | 51 total; agents on other embodiments consulted 44 |
| Tools evolved | 33 total; agents on other embodiments executed 29 |
| Outcome with evolved library | Fresh agents completed demanding tasks approaching the hardware limits of bimanual parallel-jaw grippers |

## 🚀 Availability
- Demonstrations are available at the provided URL.

## 💡 Why it matters
The coding agent studies show that post-incident rules may not transfer to held-out tasks, and that evaluation confined to the incident task can overstate effectiveness. The COHERE system demonstrates that architectural separation of execution, reset, and asynchronous reflection enables continual, cross-embodiment skill improvement on physical robots without human intervention.

#AIagents #CodingAgents #Robotics #SelfImprovement #Evaluation #COHERE

---

*Source: [Evaluating Process Rules for AI Coding Agents: A Three-Layer Framework for Compliance, Transfer, and Judge Reliability](https://arxiv.org/abs/2612.27948v1)*
*Source: [Scaling Unattended Evolution of Robot-Use Agents in the Real World](https://arxiv.org/abs/2612.27471v1)*
