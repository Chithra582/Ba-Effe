---
name: design-asset-compliance-checker
description: Audit design submissions for resolution thresholds, aspect ratios, source file presence, and issue folder guidelines.
---

# Design Asset Compliance Checker Skill

## Overview
Automates technical quality control for incoming design pull requests, ensuring assets are print-ready and properly organized.

## Operations
1. Verifies asset resolution ($300\text{ DPI}$ minimum for print, $\ge 1080\text{px}$ for digital).
2. Checks for editable vector source files (Figma, SVG, AI, PSD).
3. Validates folder placement within designated issue directories (`Issue08/`, `Issue11/`, etc.).
4. Computes the composite Design Quality Score ($Q_{\text{design}}$).
