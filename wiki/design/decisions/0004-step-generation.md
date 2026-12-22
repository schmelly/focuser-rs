---
type: Decision
title: "ADR-0004: Hardware-timer-driven STEP/DIR with a first-principles trapezoidal ramp"
description: Motion uses STEP/DIR pulses to the TMC2209, timed per step by a hardware-timer interrupt, with a trapezoidal ramp derived from first principles behind a StepGenerator trait.
tags: [adr, motion, stepper, timer, ramp]
generated: { by: "human:david", at: "2026-12-13T12:39:52Z" }
sources:
  - id: session-2026-12-13
    resource: ../../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
  - id: rasa-focuser
    resource: ../../../wiki-sources/research/rasa-focuser.md
    title: Research report on the owner's previous C++ focuser firmware
  - id: pd-stepper
    resource: ../../../wiki-sources/research/pd-stepper.md
    title: Research report on the PD-Stepper board
---

**Status:** accepted on 2026-12-13.[^session-2026-12-13]

# Context
- **Previous firmware:** it used a trapezoidal profile with a decelerating stop, which worked well. But the step loop was polled every 1 ms, which capped the rate at about 1 kHz and added jitter.[^rasa-focuser]
- **Requirements:** a focuser needs a few hundred to about 2000 steps/s, an exact step count and a decelerated halt.
- **Interpolation:** the TMC2209 interpolates each step to 256 microsteps, so microsecond jitter in the step timing has no mechanical effect.
- **Board examples:** the PD-Stepper example firmware uses VACTUAL, where the driver runs at a commanded speed over UART and counts no position.[^pd-stepper]

# Options
- **(A) Hardware-timer interrupt per step:** exact count, simple halt, negligible CPU load.
- **(B) RMT pulse trains:** precise, but its memory is small, long ramps need refills, and halting mid-move is complex.
- **(C) MCPWM/LEDC frequency output plus PCNT counting:** a stepped ramp and off-by-one risks when stopping.
- **(D) VACTUAL:** no position count, so the position would depend entirely on the encoder.

# Decision
Option **(A)**.[^session-2026-12-13]
- **Ramp:** a trapezoidal ramp derived from first principles and implemented in a host-testable crate. It supports a move to a target, the remaining distance and a decelerating stop.
- **Timing:** a hardware-timer alarm fires a **raw high-priority interrupt handler**, not an Embassy task and never polled. The handler pulses STEP, counts the step and loads the next interval, which the ramp has already computed.
- **Abstraction:** step output sits behind a `StepGenerator` trait, so an RMT implementation stays possible.

# Consequences
- Motion stays correct while network traffic is running.
- The interface between the ramp and the interrupt (a lock-free interval queue or a shared atomic state) is designed in the [Motion context](../motion.md).
- The algorithm is documented in the code as a first-principles derivation.

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
[^rasa-focuser]: Research report on the owner's previous C++ focuser firmware
[^pd-stepper]: Research report on the PD-Stepper board
