---
type: Bounded Context
title: "Board & Power"
description: Generic subdomain encapsulating the PD-Stepper V1.1 board (pin map, power mode and VBUS monitoring, buttons, LEDs, and the ESP32 boot and partition specifics).
tags: [bounded-context, board, power, bsp, pins]
status: draft
generated: { by: "human:david", at: "2026-12-22T18:18:28Z" }
sources:
  - id: session-2026-12-13
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
---

**Subdomain type:** Generic. This page is a stub from project setup, to be elaborated in P2 (requirements and design).[^session-2026-12-13]

Board & Power is the board support layer. It owns the pin assignments, CH224K configuration, power-good and VBUS undervoltage monitoring, buttons (SW1 long press) and LEDs. It turns hardware events into domain events.

# Ubiquitous language
- **Power mode**: `5v` (power-good ignored) or, later, a PD voltage.
- **Power valid** / **power low**: undervoltage with automatic, hysteresis-based recovery.
- **Button events**: SW1 long press → reset request.

# Responsibilities
- Typed pin ownership: esp-hal peripherals moved into board structs at startup.
- CH224K configuration at boot; VBUS ADC sampling; power-low and recovery events.
- Status LEDs and button debouncing.

# Relationships
- Gates [Motion](motion.md) (driver enable).
- Sends reset requests to [Focuser](focuser.md).
- Its power state is reported by [Device Management](device-management.md).

# Requirements and decisions
- [Power requirements](../requirements/power.md)
- [ADR-0001 platform](decisions/0001-esp-hal-embassy.md)

# Open design questions (P2)
- LED semantics: which states and colours.
- How to read the NTC, if it turns out to be populated and useful.

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
