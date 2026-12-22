---
type: Open Question
title: Motor detent torque and shaft type
description: The 17HM08-1204S detent torque and whether its 5 mm shaft is round or D-cut were not found.
tags: [motor, datasheet, shaft]
sources:
  - id: motor-report
    resource: ../../wiki-sources/research/motor-optics.md
    title: 17HM08-1204S and Celestron focus mechanics report (2026-12-13)
generated:
  by: "human:david"
  at: "2026-12-13T12:42:11Z"
status: draft
---

# Question

What is the detent torque of the 17HM08-1204S, and is the 5 mm shaft D-cut or round (and what is the real shaft length)?

# Why it matters

Detent torque affects unpowered holding against the focus load; shaft type decides the coupling to the knob. The research found neither (only a single listing gives 5 mm diameter and 17 mm length).[^motor-report]

# How to resolve

Obtain the manufacturer's datasheet PDF, or inspect the physical motor.

# Blocks

[Motor 17HM08-1204S](../domain/hardware/motor-17hm08-1204s.md).

[^motor-report]: Motor and optics report, section 1 and "Unverified or not found".
