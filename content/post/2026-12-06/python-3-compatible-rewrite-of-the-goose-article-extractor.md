---
title: "Python 3 compatible rewrite of the Goose article extractor"
slug: "python-3-compatible-rewrite-of-the-goose-article-extractor"
description: "A Python 3 compatible version of Goose, an article extraction library, is now available. This version represents a complete rewrite in Python, moving away from the original Java-based implementation...."
date: 2026-12-06T22:07:20+05:30
tags: [Python, DataExtraction, WebScraping, NLP, Goose]
categories: ["AI", "Natural Language Processing", "Web Scraping", "Python", "Data Extraction"]
image: "https://avatars.githubusercontent.com/u/24511568?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Python 3 compatible rewrite of the Goose article extractor

A Python 3 compatible version of Goose, an article extraction library, is now available. This version represents a complete rewrite in Python, moving away from the original Java-based implementation. The project, initially developed by Xavier Grangier, is designed to process news articles and article-type web pages to extract key content and metadata.

## 🔍 Overview
Goose is an article extractor that processes web pages to identify the main body text and associated metadata. The original Goose was written in Java and later converted to a Scala project. The new Python 3 version is a complete rewrite of that functionality. The software aims to extract the following information from a given article:
- Main text of an article
- Main image of the article
- Any YouTube or Vimeo movies embedded in the article
- Meta description
- Meta tags

## 🧩 How it works
Goose is now language-aware. Users can configure the tool in two ways:
- Pass a `Configuration()` object to Goose
- Pass a configuration dictionary

The tool supports switching between parsers. By default, it uses the lxml html parser, but it can also be configured to use the lxml soup parser. Additionally, Goose can be set to be more lenient on network exceptions by setting the `strict` configuration property to `false`.

## ⚙️ Key details
- **Licensing**: Goose is licensed by Gravity.com under the Apache 2.0 license.
- **Image Fetching**: Image fetching can be enabled using the `enable_image_fetching` configuration property.
- **Documentation**: Online documentation is available on Read the Docs, which contains more in-depth details.

## 🚀 Availability
The library can be installed using `pip`. There are three installation options:
- Install with all supported languages, which includes additional dependencies
- Install the minimal version
- Install dependencies for a single language

#Python #DataExtraction #WebScraping #NLP #Goose

---

*Source: [goose3/goose3](https://github.com/goose3/goose3)*
