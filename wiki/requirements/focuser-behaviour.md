---
type: Requirement
title: Focuser behaviour requirements
description: How the focuser shall position, halt, reset, compensate backlash and persist its position on a Celestron RASA 8 or EdgeHD 8 with a directly coupled knob motor.
tags: [focuser, position, backlash, persistence]
status: draft
generated: { by: "human:david", at: "2026-12-22T18:09:41Z" }
sources:
  - id: session-2026-12-13
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
  - id: homing-session
    resource: ../../wiki-sources/sessions/2026-12-22-homing-out-of-scope.md
    title: Homing out of scope, 2026-12-22
---

These requirements describe the core domain, which is the [Focuser bounded context](../design/focuser.md). The mechanics and optics behind them are in [focuser optics and mechanics](../domain/focuser-optics-and-mechanics.md). The motor drives the focus knob directly, without gears.[^session-2026-12-13]

# Requirements

## REQ-FOC-001: Absolute positioning
The focuser shall be absolute. Positions are integer steps in `0..=MaxStep`, and `MaxStep` and `MaxIncrement` are set per profile. A move to a target shall end with the reported `Position` equal to the target.[^session-2026-12-13]

## REQ-FOC-002: Halt
`Halt` shall decelerate the motor to a stop at the configured acceleration. `IsMoving` shall stay true until the motor has actually stopped, and the resulting `Position` shall be the step count where it stopped.[^session-2026-12-13]

## REQ-FOC-003: Position persistence
The current position shall survive reboots and power loss. It is stored when motion stops and after a reset.[^session-2026-12-13]
- *Acceptance:* move, power-cycle, reconnect, and `Position` is unchanged.

## REQ-FOC-004: Soft position reset
Resetting sets the logical position to `floor(MaxStep / 2)` without moving the motor and persists it immediately.
- *Triggers:* the Alpaca action `ResetPosition`, or a long press on SW1.
- *When moving:* while a move is in progress, the reset shall be refused with InvalidOperation, and the button shall be ignored.[^session-2026-12-13]
- *Rationale:* RASA and EdgeHD focusers have no usable mechanical endstops. The user turns the knob to a known region and resets.

## REQ-FOC-005: Backlash compensation
The focuser shall compensate backlash by overshoot-and-return. Every move whose final direction differs from the profile's `final_approach` (`inward` | `outward`) overshoots the target by `backlash_steps` and then approaches it in the `final_approach` direction.[^session-2026-12-13]
- *Defaults:* it is enabled by default with a non-zero `backlash_steps`. The defaults for the Celestron profiles follow Celestron's advice to finish focusing anticlockwise; each profile states in a comment how `inward`/`outward` maps to knob `cw`/`ccw`. The final values come from the calibration in P5.
- *Transparency:* `IsMoving` stays true for the whole sequence, and the reported `Position` never includes the overshoot.

## REQ-FOC-006: Position per profile
Each profile shall keep its own persisted position. Switching profiles loads that profile's last position.[^session-2026-12-13]

## REQ-FOC-007: Homing (out of scope)
Homing is out of scope by any method: StallGuard, encoder stall detection or endstop switches. The focuser shall never deliberately drive into a mechanical endstop of the mirror cell. The user brings the telescope into rough focus by hand. The soft position reset (REQ-FOC-004) sets the logical position, and the client's autofocus finds exact focus.[^homing-session]

## REQ-FOC-008: Temperature compensation (out of scope)
Temperature compensation is out of scope. Refocusing is done by periodic autofocus runs in the client.[^session-2026-12-13]

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
[^homing-session]: Homing out of scope, 2026-12-22
