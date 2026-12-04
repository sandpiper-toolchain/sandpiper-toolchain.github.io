---
title: "Fall 2026 Update: Sandplover, Benchmarks, and Community Growth"
date: 2026-11-20
layout: post
categories: software community
excerpt: >-
  A roundup of recent developments across the sandpiper toolchain, from sandplover improvements to growing community engagement.
---

As fall 2026 ends, we're reflecting on progress across the sandpiper toolchain. While we've detailed major milestones like [sandsuet-checker 1.0]({% post_url 2026-09-10-sandsuet-checker-reaches-1-0 %}) and the [introduction of geomorphology benchmarks]({% post_url 2026-10-30-benchmarks-infrastructure-modernization %}), other key areas have advanced.

### Sandplover: Measuring Depositional Data Cubes

[Sandplover](https://github.com/sandpiper-toolchain/sandplover) helps researchers extract quantitative information from 3D scans of sedimentary systems. Recent focus has been on:
- **Better Measurement**: Refined tools for extracting stratigraphic surfaces and tracking morphologic evolution.
- **Sandsuet Integration**: Seamless workflow from raw scans to sandsuet-formatted datasets.
- **Community Input**: Active identification of documentation gaps via GitHub issues.

### Experimental Infrastructure: Redknot and Confluence

As detailed in our [October update]({% post_url 2026-10-18-experimental-infrastructure-updates %}), we've significantly upgraded our hardware orchestration. The [Redknot motion control system](https://github.com/sandpiper-toolchain/redknot) now features enhanced safety stops, a prototype SICK laser scanner integration, and refined script management. Simultaneously, [Confluence](https://github.com/sandpiper-toolchain/confluence) has moved to a production-ready systemd deployment with expanded support for MASSA sensors and industrial VFDs, ensuring more reliable data acquisition.

### Benchmarks Growth

Following the launch of the benchmarks platform, the repository is rapidly evolving:
- **Declarative Scoring**: The transition to YAML-based scoring is complete; adding benchmarks now requires no Python code.
- **Expanding Case Library**: We've already integrated benchmarks for Experimental Basin Morphology and the Selenga Delta, with more cases covering fan-deltas and tidal flats in development.
- **Website & Stability**: Updated templates and stronger CI/CD pipelines ensure that results are visualized clearly and updated reliably.

### Community and Standards

We're seeing growing participation:
- **Contributions**: Increased PR and issue activity, including community-led developments for `sandsuet-checker`.
- **Education**: Research groups are incorporating sandpiper tools into their teaching.
- **Sandsuet v2**: We are collecting feedback on the [sandsuet specification](https://github.com/sandpiper-toolchain/sandsuet) for potential v2 enhancements (e.g., multi-phase materials, better provenance).

### Looking Ahead to 2027

Upcoming priorities include:
- **Sandplover v2**: Advanced stratigraphic analysis and performance optimizations.
- **Render Pipeline**: Improving documentation and functionality for the [render repository](https://github.com/sandpiper-toolchain/render).
- **Expanded Hardware**: Better sensor integration and real-time monitoring in Redknot and Confluence.
- **New Benchmarks**: Expanding the collection to include diverse scales and processes.

### Get Involved

Use the tools, report issues, or contribute code by checking the "good first issue" labels. If you have quality-controlled datasets, consider contributing them to the benchmarks collection.

Explore the [Organization page](https://github.com/sandpiper-toolchain) to see all projects.
