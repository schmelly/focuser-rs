---
type: Requirement
title: Configuration and profile requirements
description: How the device shall be configured through a TOML file in flash, with per-telescope profiles and device-wide settings.
tags: [configuration, toml, profiles, persistence]
status: draft
generated: { by: "human:david", at: "2026-12-23T18:42:54Z" }
sources:
  - id: session-2026-12-13
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
  - id: conformance-session
    resource: ../../wiki-sources/sessions/2026-12-23-alpaca-conformance.md
    title: Alpaca conformance decisions, 2026-12-23
---

These requirements belong to the [Configuration & Persistence bounded context](../design/configuration-and-persistence.md). The decisions behind them are [ADR-0005](../design/decisions/0005-storage-layout.md) and [ADR-0007](../design/decisions/0007-profiles-in-one-toml.md).

# Requirements

## REQ-CFG-001: TOML configuration in flash
Configuration shall be one TOML file stored in a dedicated raw flash partition. At first it is written from the host with `espflash write-bin`.[^session-2026-12-13]

## REQ-CFG-002: Validation and fallback
At boot the firmware shall parse and validate the TOML. If the file is missing or invalid, or `active_profile` names a profile that does not exist, it shall run on built-in defaults and report a warning through the log and `/x/info`. Changes to the TOML take effect at restart.[^session-2026-12-13]

## REQ-CFG-003: Profiles
The TOML shall contain named profiles, `[profiles.<name>]`, plus device-wide settings.[^session-2026-12-13]
- **Per profile:**
  - microsteps, speed, acceleration, run current, hold current, `invert_direction`
  - `max_step`, `travel_per_rev_um` (there is no `max_increment`; see [REQ-ALP-007](alpaca-interface.md)[^conformance-session])
  - backlash settings (`final_approach`, `backlash_steps`)
  - encoder tolerances
- **Device-wide:**
  - `active_profile`
  - network
  - power
  - logging
  - identity (name, UniqueID); the device number is fixed at 0[^conformance-session]
- **Shipped profiles:** `rasa8` and `edgehd8`. Their defaults are 4× microstepping, `max_step` 9600 and `travel_per_rev_um` 750; the travel value is an unverified placeholder to calibrate.

## REQ-CFG-004: Profile switching
The active profile shall be switchable at runtime, while idle only, through the Alpaca action `SetProfile <name>` or `PUT /x/profile`. `GET /x/profile` lists the profiles and shows the active one. The choice is persisted and overrides the TOML's `active_profile` until the next config upload.[^session-2026-12-13]

## REQ-CFG-005: Config upload over HTTP (`deferred`)
`PUT /x/config` for uploading a new TOML is deferred.[^session-2026-12-13]

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
[^conformance-session]: Alpaca conformance decisions, 2026-12-23
