---
type: Open Question
title: Verify PD-Stepper pin map against the schematic
description: The PD-Stepper V1.1 pin map comes from example firmware and schematic text strings, not net connectivity, and has a GPIO7 SPREAD/NTC ambiguity.
tags: [pin-map, pd-stepper, schematic]
sources:
  - id: pd-report
    resource: ../../wiki-sources/research/pd-stepper.md
    title: PD-Stepper research report (joshr120/PD-Stepper @ 3c40073)
generated:
  by: "human:david"
  at: "2026-12-13T12:42:11Z"
status: draft
---

# Question

Does the pin map in [PD-Stepper V1.1](../domain/hardware/pd-stepper-v1-1.md) match the schematic nets, and in particular what is on GPIO7 (NTC ADC, SPREAD, or both)?

# Why it matters

All example sketches and ESPHome files agree with each other, but the research could not read the schematic PDF; only part and note strings from the Altium document were available. A wrong pin could drive a wrong net, for example enabling the driver or selecting the PD voltage.[^pd-report] The `SPREAD` define (7) collides with the NTC (7).[^pd-report]

# How to resolve

Read the schematic PDF (`PCB/PD Stepper V1.1 Schematic.pdf` in the upstream repo) visually and check each GPIO net; confirm the GPIO7 net, the CH224K CFG/PG nets, TMC UART TX/RX separation, button pull-ups and the VBUS and NTC divider values; optionally continuity-test on the board.[^pd-report]

# Blocks

[PD-Stepper V1.1](../domain/hardware/pd-stepper-v1-1.md), [TMC2209](../domain/hardware/tmc2209.md), [AS5600](../domain/hardware/as5600.md).

[^pd-report]: PD-Stepper research report, header and section 3.
