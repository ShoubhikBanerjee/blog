---
title: "Databricks Labs introduces dbldatagen for Spark-based synthetic data generation"
slug: "databricks-labs-introduces-dbldatagen-for-spark-based-synthetic-data-generation"
description: "Databricks Labs has introduced `dbldatagen`, a Python library designed to generate large synthetic data sets within Databricks environments using Spark."
date: 2026-11-30T22:10:31+05:30
tags: [Databricks, SyntheticData, Spark, Python, DataEngineering]
categories: ["AI", "Data Engineering", "Machine Learning", "Software Development"]
image: "https://avatars.githubusercontent.com/u/49501376?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Databricks Labs introduces dbldatagen for Spark-based synthetic data generation

Databricks Labs has introduced `dbldatagen`, a Python library designed to generate large synthetic data sets within Databricks environments using Spark.

## 🔍 Overview
The `dbldatagen` project allows users to generate synthetic data for testing, benchmarking, demos, and other uses. It supports generating data at scale, reaching up to billions of rows within minutes when using appropriately sized clusters. The generated data can also be used within a Databricks Delta Live Tables pipeline as a synthetic data generation source.

## 🧩 Capabilities
* **Data Consistency**: Generates repeatable, predictable data to support the production of multiple tables, Change Data Capture, and merge and join scenarios with consistency between primary and foreign keys.
* **Type Support**: Generates synthetic data for all Spark SQL supported primitive types as a Spark data frame, which may be persisted, saved to external storage, or used in other computations.
* **Value Generation Options**:
    * Ranges of dates, timestamps, and numeric values.
    * Discrete values, including both numeric and text.
    * Values at random or based on the values of other fields (either based on the `hash` of the underlying values or the values themselves).
    * Arrays of values for ML-style feature arrays.
* **Advanced Customization**:
    * Ability to specify a distribution for random data generation.
    * Applying weights to the occurrence of values.
    * Use of SQL expressions in synthetic data generation.
    * Plugin mechanism to allow the use of 3rd party libraries such as Faker.
* **Schema and Data Integration**:
    * Generating values to conform to a schema or independent of an existing schema.
    * Experimental feature to generate synthetic data generation code from existing schema or data.
    * Use of standard datasets for quick generation of synthetic data.

## ⚙️ Technical Details
* **Compatibility**: Compatible with Pyspark 3.4.1 and Python 3.10.12 or later.
* **Runtime Support**: Compatible with Databricks runtime 13.3 LTS and later releases.
* **Catalog Support**: Provides Unity Catalog compatibility.

## 🚀 Availability
The library can be installed using `pip install dbldatagen`. The installation command can be invoked within a Databricks notebook, a Delta Live Tables pipeline, and Databricks community edition.

#Databricks #SyntheticData #Spark #Python #DataEngineering

---

*Source: [databrickslabs/dbldatagen](https://github.com/databrickslabs/dbldatagen)*
