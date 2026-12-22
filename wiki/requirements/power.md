---
type: Requirement
title: Power requirements
description: How the firmware shall run the PD-Stepper from a 5 V USB-C host port, protect against undervoltage and later select USB-PD voltages.
tags: [power, usb-pd, ch224k, vbus]
status: draft
generated: { by: "human:david", at: "2026-12-22T18:18:26Z" }
sources:
  - id: session-2026-12-13
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
  - id: pd-stepper
    resource: ../../wiki-sources/research/pd-stepper.md
    title: Research report on the PD-Stepper board
  - id: uv-session
    resource: ../../wiki-sources/sessions/2026-12-22-undervoltage-recovery.md
    title: Undervoltage recovers automatically, 2026-12-22
---

The goal is a **single USB-C cable** from the MiniPC that both powers the board and carries data. The rig runs from a power station, so consumption matters, although the MiniPC and the dew heaters dominate it.[^session-2026-12-13] The hardware facts are on the [PD-Stepper V1.1](../domain/hardware/pd-stepper-v1-1.md) page, and the design is in the [Board & Power bounded context](../design/board-and-power.md).

# Requirements

## REQ-PWR-001: 5 V mode
With `power.mode = "5v"`, the firmware shall configure the CH224K for 5 V and run the driver without waiting for power-good. Power-good stays inactive on a plain 5 V host.[^session-2026-12-13][^pd-stepper]

## REQ-PWR-002: Undervoltage protection with automatic recovery
The firmware shall monitor VBUS through the board's divider. When VBUS falls below `power.undervoltage_v` (default 4.6 V), it shall disable the driver and log a warning.[^session-2026-12-13] It shall **recover automatically**, with no latched fault, so a short, harmless dip does not end an imaging session.[^uv-session] The details below are proposed and not yet confirmed by the owner:
- *Recovery:* re-enable the driver once VBUS has stayed at or above `power.recovery_v` (default 4.75 V, which gives hysteresis) for `power.recovery_ms` (default 500 ms).
- *Interrupted move:* stop counting steps. Report the counted position, with `IsMoving` false, and log a warning. The move is not resumed, so the client decides.
- *While low:* reject new moves with an Alpaca error.
- *After recovery:* check the encoder as in REQ-MOT-005, correcting back to the held position if needed.
- *Reporting:* each event is counted in `/x/info`.

## REQ-PWR-003: Safe boot
At boot the firmware shall drive the CH224K configuration pins to the configured voltage before enabling anything else. It shall keep the driver disabled until power is valid for the active mode.[^pd-stepper]

## REQ-PWR-004: Power measurement (verification task)
In P3 the owner's USB-C tester measures:
- the power profile the MiniPC port advertises
- the current drawn while idle, holding and moving

The results are recorded as a Hardware page.[^session-2026-12-13]

## REQ-PWR-005: USB-PD voltage selection (`deferred`)
Choosing a PD voltage (9/12/15/20 V) in configuration, gated by power-good, is planned but deferred.[^session-2026-12-13]

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
[^pd-stepper]: Research report on the PD-Stepper board
[^uv-session]: Undervoltage recovers automatically, 2026-12-22
