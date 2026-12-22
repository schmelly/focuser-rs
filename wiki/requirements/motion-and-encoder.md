---
type: Requirement
title: Motion and encoder requirements
description: How the firmware shall generate stepper motion, drive the TMC2209 and use the AS5600 encoder to verify position and detect slip.
tags: [motion, stepper, tmc2209, encoder, as5600]
status: draft
generated: { by: "human:david", at: "2026-12-22T18:18:28Z" }
sources:
  - id: session-2026-12-13
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
  - id: motor-optics
    resource: ../../wiki-sources/research/motor-optics.md
    title: Research report on the motor, Celestron focusers and the CFZ
  - id: encoder-session
    resource: ../../wiki-sources/sessions/2026-12-22-encoder-warnings.md
    title: Encoder deviations are warnings, 2026-12-22
  - id: homing-session
    resource: ../../wiki-sources/sessions/2026-12-22-homing-out-of-scope.md
    title: Homing out of scope, 2026-12-22
---

These requirements belong to the [Motion bounded context](../design/motion.md). For the hardware see the [TMC2209](../domain/hardware/tmc2209.md), [AS5600](../domain/hardware/as5600.md) and [17HM08-1204S](../domain/hardware/motor-17hm08-1204s.md) pages. The design choice for step generation is [ADR-0004](../design/decisions/0004-step-generation.md).

# Requirements

## REQ-MOT-001: Ramped motion
Moves shall follow a trapezoidal velocity profile. Each profile sets the maximum speed and the acceleration; the defaults are 1600 steps/s (1 rev/s at 4× microstepping) and 6400 steps/s².[^session-2026-12-13]

## REQ-MOT-002: Exact step accounting
Each STEP pulse shall be counted exactly, so the logical position equals the commanded steps without relying on the encoder. Step timing shall be hardware-timed, not derived from a polling loop.[^session-2026-12-13]

## REQ-MOT-003: Configurable microstepping and currents
Each profile shall configure microstepping (default 4×), run current (default 400 mA RMS) and hold current (default 100 mA RMS).[^session-2026-12-13]

## REQ-MOT-004: Holding torque
Whenever the device is powered and VBUS is not low (REQ-PWR-002), the driver shall stay enabled with at least the hold current, so the knob is always held.[^session-2026-12-13]

## REQ-MOT-005: Post-move encoder verification
After every move the firmware shall compare the AS5600 multi-turn angle with the commanded position. If the error exceeds `move_tolerance_steps` (proposed default: 2), it shall make up to `max_corrections` correcting moves (proposed default: 2).[^session-2026-12-13]
- *Remaining error:* it is a **warning, never a fault**. It is logged and counted in `/x/info`, and motion stays available.[^encoder-session]
- *Encoder resolution:* the AS5600's 4096 counts per revolution are finer than the 1600 steps per revolution at 4×.[^motor-optics]

## REQ-MOT-006: Slip detection while holding
While idle, the firmware shall watch the encoder and log a **warning, never a fault**, when the shaft drifts more than `hold_slip_tolerance_steps` from the held position. The warning is counted in `/x/info`.[^encoder-session]
- *Default:* 4 steps, about 1.9 µm at the 750 µm/rev placeholder and 4× microstepping. That is about one fifth of the RASA 8 critical focus zone and about 10 encoder counts, so it stays above encoder noise.[^session-2026-12-13]

## REQ-MOT-007: Direction mapping
Each profile shall have `invert_direction`, which maps increasing position to the motor's rotation sense.[^session-2026-12-13]

## REQ-MOT-008: Continuous closed-loop control (`deferred`)
Continuous encoder-based correction during motion is planned but deferred.[^session-2026-12-13]

## REQ-MOT-009: StallGuard homing (out of scope)
Homing is out of scope; see REQ-FOC-007 in [focuser behaviour](focuser-behaviour.md).[^homing-session]

## REQ-MOT-010: Alerting on encoder warnings (`deferred`)
Actively notifying the user of encoder warnings is planned but deferred.[^encoder-session]

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
[^motor-optics]: Research report on the motor, Celestron focusers and the CFZ
[^encoder-session]: Encoder deviations are warnings, 2026-12-22
[^homing-session]: Homing out of scope, 2026-12-22
