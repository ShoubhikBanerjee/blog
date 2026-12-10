---
title: "Training AI Tutors Against User Models Improves Engagement and Learning"
slug: "training-ai-tutors-against-user-models-improves-engagement-and-learning"
description: "Large language models designed for education are typically trained to follow effective pedagogy, such as scaffolding student learning and helping students self-correct without giving direct answers...."
date: 2026-12-10T22:09:02+05:30
tags: [LLM, Education, ReinforcementLearning, AIPedagogy]
categories: ["AI", "Machine Learning", "Natural Language Processing", "AI Agents", "Education Technology"]
author: "Shoubhik Banerjee"
draft: false
---

# Training AI Tutors Against User Models Improves Engagement and Learning

Large language models designed for education are typically trained to follow effective pedagogy, such as scaffolding student learning and helping students self-correct without giving direct answers. However, these tutors are usually trained using supervised learning and reinforcement learning against a simulated student that acts as a helpful assistant. Because these simulated students are always enthusiastic and responsive, current tutors struggle to keep real learners engaged when they become less cooperative, often leaking solutions too frequently.

## 🧩 How it works
To address the limitations of assistant-based simulated students, developers have shifted to training tutors with reinforcement learning against a user model. This model is an LLM trained to imitate human users rather than acting as a helpful assistant. Key characteristics of this approach include:
- The user model can lose interest and quit the conversation at any time, mimicking real student behavior.
- Tutors must keep the user model engaged to successfully teach it.
- Training uses a combination of two rewards: an engagement reward to maintain attention and a learning reward to uphold pedagogy.

| Reward Type | Purpose |
| :--- | :--- |
| Engagement Reward | Keeps the student's attention, enabling longer conversations where learning occurs in later turns |
| Learning Reward | Maintains effective pedagogical practices |

Evidence indicates that the engagement reward is key to learning, as staying engaged allows for longer interactions where learning happens. Overall, these tutors achieve higher judged learning than prior models while leaking fewer solutions.

## 🚀 Availability
Two open-source tutors have been released: one designed for easier math problems and one for harder math problems.

#LLM #Education #ReinforcementLearning #AIPedagogy

---

*Source: [Optimizing Tutor LLMs for Pedagogy While Maintaining Student Engagement](https://arxiv.org/abs/2612.14193v1)*
