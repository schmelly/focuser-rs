---
okf_version: "0.3"
title: PD-Stepper Alpaca Focuser knowledge base
description: Requirements, domain facts, design (bounded contexts and ADRs), open questions, procedures and the work plan for a Rust ASCOM Alpaca focuser firmware on the PD-Stepper V1.1 (ESP32-S3) board; use it before working on the firmware.
license: MIT OR Apache-2.0
---

# PD-Stepper Alpaca Focuser knowledge base

Read [the work plan](work-plan.md) first: it gives the current main goal and status. Conventions are in the repository's `CLAUDE.md`. Raw sources sit outside this bundle in `../wiki-sources/`.

## Plan

* [Work plan](work-plan.md) - Living plan of the focuser firmware project stating the current main goal, the phase sequence, next steps and their status; rewritten whenever a major step finishes.
* [Log](log.md) - Chronological change log, newest first.

## Requirements

* [Requirements](requirements/index.md) - What the firmware shall do, as REQ-<AREA>-NNN statements with acceptance criteria.

## Domain

* [Domain](domain/index.md) - Facts about ASCOM Alpaca, focuser optics and mechanics, and the legacy firmware.
* [Hardware](domain/hardware/index.md) - Facts about the PD-Stepper board, TMC2209, AS5600, motor and ESP32-S3 USB.

## Design

* [Design](design/index.md) - Bounded contexts (one per subdomain) and architecture.
* [Decision records](design/decisions/index.md) - ADRs 0001–0008.

## Open questions

* [Open questions](open-questions/index.md) - Unresolved facts and decisions, with what each one blocks.

## Procedures

* [Procedures](procedures/index.md) - How-tos such as the ESP32 development environment and flashing.
