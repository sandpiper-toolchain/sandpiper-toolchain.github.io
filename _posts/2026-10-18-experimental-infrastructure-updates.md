---
title: Building Better Experimental Infrastructure
date: 2026-10-18
layout: post
categories: hardware
excerpt: >-
  Updates to Redknot motion control and Confluence data acquisition systems improve precision and reliability for experimental workflows.
---

The sandpiper toolchain extends beyond software to the hardware and infrastructure that generates geomorphology data. This fall, we've upgraded two key systems: **Redknot** (motion control) and **Confluence** (data acquisition).

### Redknot: Precision Motion Control

[Redknot](https://github.com/sandpiper-toolchain/redknot) manages motion control and data acquisition on the Beckhoff platform. Recent updates focus on safety and usability:

- **Enhanced Safety**: Added hardcoded safety stops, basin boundary controls with automatic speed reduction, and improved axis homing.
- **Intuitive Interface**: Reorganized controls for better clarity and refined script management to prevent user error.
- **New Capabilities**: A prototype SICK laser scanner integration enables real-time topographic monitoring.
- **Reliable Data**: Refined CSV output with persistent writes every 10 minutes to prevent data loss.

### Confluence: Flexible Data Integration

[Confluence](https://github.com/sandpiper-toolchain/confluence) converts sensor signals (analog, serial, Modbus) into MQTT messages for the sandpiper ecosystem.

- **Production Deployment**: Now runs as a systemd service on Linux with automated setup scripts for easier facility deployment.
- **Expanded Hardware**: New interface modules for Fuji/Frenic VFDs (with improved error reporting), NodeStats for system health, and MASSA sensors.
- **Better Config**: Simplified JSON configuration and dynamic module loading based on active interfaces.
- **Improved Stability**: Better error handling for Modbus communication failures.

### Ecosystem Integration

These tools work together to create a data pipeline:
1. **Confluence** collects sensor data.
2. **Redknot** manages scanner positioning.
3. Data flows via MQTT to real-time monitoring.
4. Results are rendered into **sandsuet** format for analysis.

Explore [Redknot](https://github.com/sandpiper-toolchain/redknot) and [Confluence](https://github.com/sandpiper-toolchain/confluence) on GitHub.
