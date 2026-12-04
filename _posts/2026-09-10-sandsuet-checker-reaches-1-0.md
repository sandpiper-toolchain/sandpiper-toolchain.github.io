---
title: "Sandsuet-Checker 1.0: Stable Data Validation"
date: 2026-09-10
layout: post
categories: software tools
excerpt: >-
  sandsuet-checker reaches version 1.0 with improved stability, comprehensive testing, and a refined API.
---

[sandsuet-checker](https://github.com/sandpiper-toolchain/sandsuet-checker) is available! Version 1.0 release validates datasets against the [sandsuet specification](https://github.com/sandpiper-toolchain/sandsuet).


### Core Capabilities

The 1.0 API provides stable validation for:
- **CF Conventions**: Ensures interoperability with geoscience tools.
- **Dimensions & Coordinates**: Catches common gridded data mistakes.
- **Attributes**: Verifies required metadata.
- **Units**: Validates physical units using the `cf-units` library.

### Quick Start

```bash
pip install sandsuet-checker
```

```python
import xarray as xr
from sandsuet_checker import SandsuetChecker

ds = xr.open_dataset('my_experiment.nc')
checker = SandsuetChecker(ds)
results = checker.run_all()

for check_name, passed in results.items():
    print(f"{'✓' if passed else '✗'} {check_name}")
```

Check out the [source on GitHub](https://github.com/sandpiper-toolchain/sandsuet-checker) or install via [PyPI](https://pypi.org/project/sandsuet-checker/).
