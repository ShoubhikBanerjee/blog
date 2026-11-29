---
title: "NeoRead Pro Launches as Local-First AI E-Book and PDF Reader"
slug: "neoread-pro-launches-as-local-first-ai-e-book-and-pdf-reader"
description: "NeoRead Pro has launched its official GitHub mirror, offering a local-first EPUB and PDF AI reader designed for reading e-books and research papers, comparing translations, and asking AI questions..."
date: 2026-11-29T18:07:56+05:30
tags: [NeoRead, EBookReader, PDFTools, LocalAI, Productivity]
categories: ["AI", "Developer Tools", "AI Applications", "Productivity", "Document Processing"]
image: "https://avatars.githubusercontent.com/u/62256044?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# NeoRead Pro Launches as Local-First AI E-Book and PDF Reader

NeoRead Pro has launched its official GitHub mirror, offering a local-first EPUB and PDF AI reader designed for reading e-books and research papers, comparing translations, and asking AI questions based on the original text. The application emphasizes data locality, keeping documents, reading progress, and notes on the user's machine, while providing optional AI integration for enhanced reading assistance.

## 🔍 Overview

NeoRead is a desktop application that manages a separate book library for EPUB and PDF files and a paper library exclusively for PDFs. It provides core features including directory navigation, search, bilingual comparison, annotations, and AI-assisted reading. The software is built with a Go service, Web interface, and Electron shell.

*   **Document Limits:** The paper library accepts PDFs up to 50 MB and 150 pages. Files exceeding 50 pages trigger a confirmation prompt before processing.
*   **Metadata Management:** Users can edit author, year, source, DOI, arXiv ID, and abstract information. Importing PDFs or links automatically queues a search process to fill in missing metadata, updating only found fields while preserving manual edits.
*   **Conference Recognition:** The app uses an internal table referencing the CCF 7th edition to identify common computer science and engineering conferences. It displays abbreviations (hovering reveals full titles) without altering stored citations or exports.

## 🧩 How it works

The application utilizes specific technical stacks for rendering and processing documents:

| Feature | Technology / Method |
| :--- | :--- |
| EPUB Kernel | Readium Go Toolkit for parsing; in-app rendering |
| PDF Kernel | PDF.js Viewer |
| EPUB Search | SQLite FTS5 with substring matching |
| PDF Search | Page-by-page text search |
| Translation | Local parsing of text and layout; converts formula images to LaTeX |
| AI Integration | Runs via built-in "Pi" or external accounts/API keys |

Reading features include continuous scrolling or page turning for both EPUB and PDF formats. For PDFs, the app supports scaling and width fitting, while EPUBs allow customization of font size, line spacing, and margins. The interface features a left sidebar for directory and search, a central content area, and a right sidebar for AI chat and notes, with adjustable widths and collapsible panels.

## ⚙️ Key details

**Bilingual Comparison and Annotations**
*   **Synchronization:** In comparison mode, the translation aligns with the original text once the user stops scrolling. Sentence hovering links the corresponding segments in both languages.
*   **Sharing:** Annotations, including bookmarks, highlights, and questions, are shared between the original and translated views.
*   **Customization:** Users can set distinct fonts, sizes, and weights for translations. The interface supports light, dark, paper, and system-following themes.
*   **Extraction:** Annotations can be exported as Markdown or shared via `neoread://` desktop links.

**AI and Metadata Capabilities**
*   **AI Models:** Users can log in to ChatGPT, Claude, or Kimi Code, or use vendor API keys and custom compatible interfaces. AI is an optional feature; local reading, searching, and annotation work without AI account login.
*   **Query Context:** Standard prompts include the paper title and abstract; this can be expanded to include chapter text. Cited selections include their chapter context.
*   **Citation Formatting:** Supports GB/T 7714, APA, BibTeX, and RIS formats. Users can copy single citations or export in batches.
*   **External Integration:** A Chrome extension called NeoRead Connector allows importing PDFs, metadata, and offline snapshots from paper pages. The app also supports migrating data from local Zotero, including PDFs, metadata, tags, notes, and convertible annotations.

## 🚀 Availability

The official NeoRead Pro installation packages are available on the new GitHub mirror:

*   **Platforms:** AMD64 Windows (EXE) and Apple Silicon Mac (DMG, with ZIP for in-app updates).
*   **Unsupported:** No packages are currently provided for Intel Mac or Linux.
*   **Source Code:** The included source archives contain public code only; the attached binaries are not built from this repository. Building from source requires Node.js 22+, pnpm 10.30.3, and Go 1.26.5+.
*   **Updates:** The app checks for new versions with progress display. macOS updates in-place with fixed certificates, while Windows verifies and silently reinstalls.

#NeoRead #EBookReader #PDFTools #LocalAI #Productivity

---

*Source: [cynicalight/NeoRead](https://github.com/cynicalight/NeoRead)*
