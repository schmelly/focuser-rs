---
type: Bounded Context
title: "Motion"
description: Supporting subdomain that executes motion plans as timed STEP/DIR pulses, configures the TMC2209 and verifies position with the AS5600 encoder.
tags: [bounded-context, motion, tmc2209, as5600, ramp]
status: draft
generated: { by: "human:david", at: "2026-12-13T13:30:00Z" }
sources:
  - id: session-2026-12-13
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
---

**Subdomain type:** Supporting. This page is a stub from project setup, to be elaborated in P2 (requirements and design).[^session-2026-12-13]

Motion turns a motion plan into physical rotation. A host-testable trapezoidal ramp computes the step intervals. A hardware-timer interrupt emits the steps, and the encoder checks the result.

# Ubiquitous language
- **Ramp**: trapezoidal velocity profile (accelerate, cruise, decelerate).
- **StepGenerator**: trait for emitting timed steps; the first implementation is a hardware-timer interrupt.
- **Run current / hold current** (IRUN/IHOLD), **microsteps**.
- **Encoder position**: AS5600 multi-turn count, converted to steps.
- **Slip**: encoder drift while holding.

# Responsibilities
- Ramp maths, written from first principles and host-tested.
- Timer-interrupt step emission with an exact step count, and a decelerated stop on Halt.
- TMC2209 UART configuration via the `tmc2209` driver crate. AS5600 reads via the `as5600` driver crate. Both crates are chip access only.
- Encoder logic lives here (the `motion` module of `focuser-core`), not in a driver: turn tracking across the 4095→0 wrap, count-to-step conversion, post-move verification and slip detection. All of it is tested on the host.
- Post-move verification and correction; slip monitoring at standstill.

# Relationships
- Executes plans from [Focuser](focuser.md).
- Uses pins and power state from [Board & Power](board-and-power.md): the driver is enabled only when power is valid.

# Requirements and decisions
- [Motion and encoder requirements](../requirements/motion-and-encoder.md)
- [ADR-0004 step generation](decisions/0004-step-generation.md)

# Open design questions (P2)
- The interface between ramp and interrupt: a precomputed interval queue or an on-the-fly computation inside the interrupt.
- How AS5600 multi-turn tracking and the zero reference work across power cycles.
- The TMC2209 chopper mode (stealthChop or spreadCycle) at 5 V.

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
