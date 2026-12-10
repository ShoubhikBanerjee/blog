---
title: "AfricanHealth Lingual releases 546-hour Nigerian health speech corpus"
slug: "africanhealth-lingual-releases-546-hour-nigerian-health-speech-corpus"
description: "Researchers introduced AfricanHealth Lingual, a parallel scripted speech corpus focused on maternal health, child health, and vaccination communication in four Nigerian languages: Yoruba, Hausa,..."
date: 2026-12-10T18:17:30+05:30
tags: [NaturalLanguageProcessing, SpeechRecognition, Dataset, NigerianLanguages, MaternalHealth]
categories: ["AI", "Natural Language Processing", "Speech Recognition", "Datasets", "Healthcare AI"]
author: "Shoubhik Banerjee"
draft: false
---

# AfricanHealth Lingual releases 546-hour Nigerian health speech corpus

Researchers introduced AfricanHealth Lingual, a parallel scripted speech corpus focused on maternal health, child health, and vaccination communication in four Nigerian languages: Yoruba, Hausa, Igbo, and Nigerian Pidgin. The dataset was submitted on December 9, 2026, and is available as a computational linguistics resource.

## 🧩 How it works
The corpus was developed through a unified four-stage platform workflow involving native translation, translation validation, speech recording, and recording validation. The process preserved native orthography and diacritic tone marks while linking every recording to its English prompt.

- **Source Texts**: De-identified English healthcare texts were drawn from clinical question banks, maternal-health guidelines, medical literature, electronic medical records, and chatbot conversations.
- **Clinical Review**: 13 contracted female physicians and an internal physician team reviewed 140,085 candidates over ten working days, resulting in 106,637 approved prompts.
- **Selection**: Deterministic audio auditing and parallel-first selection produced 49,980 four-language recording groups spanning 48,545 distinct English sentences.

## ⚙️ Key details
The corpus comprises 200,000 utterances totaling 546.59 hours of 16 kHz mono speech from 233 speakers. It is balanced at 50,000 utterances per language, approximately 4.36 million whitespace-delimited tokens.

| Metric | Value |
| :--- | :--- |
| Total Utterances | 200,000 |
| Total Duration | 546.59 hours |
| Speaker Count | 233 |
| Audio Format | 16 kHz mono |
| Languages | Yoruba, Hausa, Igbo, Nigerian Pidgin |

## 🔍 Overview
The authors established matched-size speaker-disjoint Automatic Speech Recognition (ASR) benchmarks by fine-tuning Whisper-small (244M) and XLS-R-300M (300M) separately per language. Evaluation used identical splits and diacritic-preserving NFC scoring.

- **Performance**: Full-test Word Error Rate (WER) ranged from 10.75% to 13.98% on Yoruba, Hausa, and Nigerian Pidgin, and from 40.27% to 40.68% on Igbo (Character Error Rate 3.75%-13.34%).
- **Model Comparison**: Across all four languages, XLS-R achieved 11.2%-24.2% lower CER and 13-32x faster greedy decoding than Whisper. However, Whisper attained lower WER on Yoruba and Nigerian Pidgin.
- **Robustness**: Restricting evaluation to strictly unseen scripts shifted WER by less than 0.9 percentage points across all eight models.

#NaturalLanguageProcessing #SpeechRecognition #Dataset #NigerianLanguages #MaternalHealth

---

*Source: [AfricanHealth Lingual: A 546-Hour Parallel Scripted Maternal and Child Health Speech Corpus for Four Nigerian Languages](https://arxiv.org/abs/2612.14539v1)*
