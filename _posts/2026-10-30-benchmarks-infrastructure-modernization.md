---
title: "Introducing Geomorphology Benchmarks"
date: 2026-10-30
layout: post
categories: benchmarks community
excerpt: >-
  A new platform for standardized geomorphology benchmarks, simplifying how researchers validate models and share reference datasets.
---

We are introducing the [sandpiper benchmarks repository](https://github.com/sandpiper-toolchain/benchmarks), a streamlined platform designed to host standardized test cases for the geomorphology community.

### Why Benchmarks Matter

Geomorphology models—whether numerical, analytical, or ML—need rigorous validation against real-world data. This repository provides a central location where researchers can:
- Compare model predictions against experimental or field observations.
- Identify strengths and weaknesses in different modeling approaches.
- Track progress as new methods evolve.

### How it Works

The platform is built to be accessible to scientists regardless of their programming expertise:

- **Declarative Scoring**: Scoring logic is defined in a simple `benchmark.yaml` file. This ensures that metrics and comparison logic are transparent, reproducible, and require no custom Python code to implement.
- **Standardized Submissions**: Modelers can submit results using a consistent file naming convention (`results.<ext>`) and metadata format, making the contribution process straightforward.
- **Automated Results**: The public benchmark website auto-generates from the repository, providing real-time results tables and contributor lists.
- **Continuous Integration**: GitHub Actions automatically validate submissions and update the website on every commit.

### Participating in the Community

The system is designed to lower the barrier for participation:

- **Modelers**: Add your results file to the appropriate benchmark directory and submit a PR.
- **Experimentalists**: Propose and contribute quality-controlled datasets as new benchmarks.
- **Method Developers**: Use the consistent interface to test new models against a diverse suite of cases.

### Current Benchmarks

Initial benchmarks include **Experimental Basin Morphology**, **Selenga Delta Shoreline Evolution**, and **Compensation Stacking**. New cases covering fan-delta morphology and tidal flat stratigraphy are currently in development.

### Get Involved

- [Browse benchmarks](https://sandpiper-toolchain.github.io/benchmarks)
- [View source on GitHub](https://github.com/sandpiper-toolchain/benchmarks)
- [Submit results](https://github.com/sandpiper-toolchain/benchmarks/blob/main/CONTRIBUTING.md)
