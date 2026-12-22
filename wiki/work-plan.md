---
type: Plan
title: Work plan
description: Living plan of the focuser firmware project stating the current main goal, the phase sequence, next steps and their status; rewritten whenever a major step finishes.
tags: [plan, status]
status: draft
generated: { by: "human:david", at: "2026-12-13T12:39:52Z" }
sources:
  - id: session-2026-12-13
    resource: ../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
---

> This is a living document. When a major step finishes it is rewritten, not appended to; the history lives in git and [the log](log.md).

# Current main goal

**P0 Setup: finish.** The owner reviews and commits the setup, rebuilds the devcontainer and checks the toolchain. Then **P1 Knowledge ingestion** starts.[^session-2026-12-13]

# Status of P0

| Step | Status |
|---|---|
| Elicitation session; decisions recorded in `wiki-sources/sessions/` | done |
| Chat export removed from git history; sources moved to `wiki-sources/` | done |
| Wiki skeleton (indexes, log, requirements, domain, design, ADRs 0001–0008, open questions, procedure) | done, all `draft` |
| `CLAUDE.md` | done |
| Devcontainer: Dockerfile toolchain, USB passthrough, firewall domains | edited, **not yet built** |
| Owner review and commit | **open (owner)** |
| Rebuild container; run the checks in [the dev-environment procedure](procedures/esp32-dev-environment.md); run the OKF validator | **open (owner, then agent)** |

# Phases

| Phase | Goal | Status |
|---|---|---|
| P0 | Project setup | nearly done |
| P1 | Knowledge ingestion: resolve the research-type [open questions](open-questions/index.md) | next |
| P2 | Requirements and design: review the `draft` requirements with the owner; work out the seven bounded contexts; new ADRs | planned |
| P3 | Walking skeleton on hardware: `esp-generate` scaffold, Cargo workspace, flash, UART log, USB-NCM ping plus HTTP hello, discovery check, USB-C power measurements | planned |
| P4 | Core domain tested on the host: `focuser-core` (typestate, plans, backlash, reset) and `alpaca-proto`; cargo-deny; license files | planned |
| P5 | Motion on hardware: TMC2209 driver, timer-driven steps, encoder verification, calibration (travel per revolution, direction mapping, backlash, hold test) | planned |
| P6 | Alpaca server, discovery and management; ConformU clean; N.I.N.A. and INDI acceptance | planned |
| P7 | Configuration and persistence: TOML partition, profiles, sequential-storage position | planned |
| Deferred | Wi-Fi with provisioning, `/setup` page, config upload, OTA, USB-PD voltage selection, continuous closed-loop control, mDNS | backlog |
| Out of scope | Homing (any method), temperature compensation | — |

# P1 work items (next)
1. Verify the Alpaca and IFocuserV4 details against the official ASCOM spec, which ascom-standards.org now makes reachable.
2. Research `indi_alpaca_focuser`: which members it calls and in what order.
3. Find a no_std (alloc-only) TOML parser.
4. Celestron focusers: knob travel per revolution; which knob rotation counts as inward or outward.
5. PD-Stepper schematic: confirm the pin map, the GPIO7 conflict, and the BOOT and RST buttons.
6. Evaluate the existing `tmc2209` and `as5600` crates on crates.io for license, async support and code quality, then decide whether to adopt or write our own.
7. If the owner pushes the newer C++ firmware with encoder support, re-analyse it with a research sub-agent.

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
