---
type: Domain Concept
title: Legacy C++ focuser firmware (lessons learned)
description: What the owner's previous classic-ESP32 Alpaca focuser firmware did (hardware, endpoints, motion parameters, state machine) and its known bugs, spec gaps and limitations, kept as reference only.
tags: [legacy, rasa-focuser, lessons-learned, alpaca]
sources:
  - id: rasa-report
    resource: ../../wiki-sources/research/rasa-focuser.md
    title: rasa_focuser analysis report (2026-12-13)
  - id: rasa-repo
    resource: https://github.com/schmelly/rasa_focuser
    title: schmelly/rasa_focuser upstream repository
  - id: ascom-report
    resource: ../../wiki-sources/research/ascom-alpaca-spec.md
    title: Research report on the official ASCOM Alpaca and IFocuserV4 sources (2026-12-23)
generated:
  by: "human:david"
  at: "2026-12-23T18:28:24Z"
status: draft
---

Reference only: the repository (about 1700 lines of C++, PlatformIO/Arduino, single visible commit 9ac23ac of 2024-04-06) was analysed but not built or run; it has no tests, CI, ConformU results or README.[^rasa-report] Source: [upstream repository](https://github.com/schmelly/rasa_focuser).[^rasa-repo] It is not to be ported 1:1; this page records what it did and where it fell short.

# Hardware

* Classic ESP32 devkit, Arduino framework, Wi-Fi with a captive-portal provisioning flow; external StepStick-style TMC2209 board on UART at 115200, address 0, sense resistor 0.11 ohm.[^rasa-report]
* Pins in code: ENABLE 5, STEP 22, DIR 23; the docs file disagreed (STEP D18, DIR D19), and GPIO22 also appears as I2C SCL for a planned but unimplemented encoder.[^rasa-report]
* No endstops, homing, temperature sensor, stall detection, display, buttons or power management.[^rasa-report]

# Motion parameters

| Parameter | Value |
|---|---|
| Motor | 0.9 deg, 400 steps/rev, 4x microsteps = 1600 steps/rev |
| Max speed | 1600 steps/s (1 rev/s) |
| Acceleration | 6400 steps/s^2, trapezoidal profile |
| MAX_STEP | 9600 (6 revolutions) |
| MAX_INCREMENT | 1600 (1 revolution) |
| Start position | 4800 (mid-range) at every boot |
| StepSize reported | 0.46875 um (0.75 mm pitch / 1600) |
| Driver | 1 A RMS, SpreadCycle enabled (comment said stealthChop), StallGuard unused, no hold-current setting |

Outputs were disabled at rest (no holding torque).[^rasa-report] Step generation ran in an RTOS task polling every 1 ms, which caps the step rate near 1 kHz, below the configured 1600 steps/s.[^rasa-report]

# Endpoints

HTTP on port 80, UDP discovery on 32227, a single device `focuser/0`; management endpoints, common members, and focuser members (absolute, halt, ismoving, maxstep, maxincrement, move, position, stepsize, tempcomp, tempcompavailable, temperature). Extra unauthenticated GET endpoints had side effects: `/reset_position`, `/calibrate_rms`, `/reset_wifi`, `/reset_esp`.[^rasa-report] Protocol background: [Alpaca protocol](ascom-alpaca-protocol.md), [IFocuserV4](ifocuser-v4.md).

# State machine

States NOT_CONNECTED, CONNECTED, MOVING with events CONNECT, MOVE, HALT. Halt moved the state back to CONNECTED while the motor was still decelerating, so IsMoving was false during deceleration. State, target position and the transaction counter were global and shared across two cores without synchronisation.[^rasa-report]

# Known bugs and spec gaps

* GET `connected` returned an inverted value.[^rasa-report]
* ClientTransactionID ignored on GET; parameter names case-sensitive; PUT parameters only from the form body.[^rasa-report]
* Only Move/Halt checked the connection state; no 0x401 for out-of-range Move (silent clamp); MaxIncrement not enforced; no InvalidOperation error.[^rasa-report] The report calls that error 0x402; the correct number is 0x40B.[^ascom-report]
* `apiversions` returned [1..7], `interfaceversion` returned 7; no action/command members; no Connect/Disconnect/DeviceState; setup page was a stub.[^rasa-report]
* JSON document buffer of 64 bytes may silently drop fields.[^rasa-report]
* Discovery compared payload without length check.[^rasa-report]
* No position persistence, backlash compensation, homing, limits configuration; hard-coded Wi-Fi AP password and UUID; sprintf-based debug macro with a 200-byte buffer.[^rasa-report]
* Documentation drift (pins, acceleration, stealthChop comments).[^rasa-report]

# Lessons

Separate connection from motion state and derive IsMoving from the motion controller; persist position; validate parameters case-insensitively; enforce not-connected and range errors; avoid polling-based step generation; keep side-effecting operations off GET; avoid hard-coded secrets.[^rasa-report]

[^rasa-report]: rasa_focuser analysis report, sections 1 to 5.
[^rasa-repo]: https://github.com/schmelly/rasa_focuser
[^ascom-report]: Research report on the official ASCOM Alpaca and IFocuserV4 sources (2026-12-23)
