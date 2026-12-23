---
type: Bounded Context
title: "Focuser (core domain)"
description: The core domain that owns the focuser's logical position, limits, connection and motion lifecycle, backlash planning and position reset.
tags: [bounded-context, focuser, core-domain, typestate]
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

**Subdomain type:** Core. This page is a stub from project setup, to be elaborated in P2 (requirements and design).[^session-2026-12-13]

Focuser turns client intent (move to a position, halt, reset) into validated motion plans and keeps the authoritative logical position. It is pure no_std Rust with no hardware dependencies. It lives in the `focuser-core` crate and is tested on the host.

# Ubiquitous language
- **Position**: logical step count in `0..=MaxStep` (newtype `Steps`).
- **Target**: requested absolute position.
- **Soft limits**: `0` and `MaxStep`. A target beyond them is clamped, never rejected.[^conformance-session]
- **Final approach**: `inward` | `outward`; **Backlash overshoot**: extra steps added for moves ending against the final approach.
- **Reset**: set position to `floor(MaxStep/2)` without motion.
- **Power low**: a transient condition while VBUS is under the threshold. Motion is blocked, and it clears automatically when power recovers. Nothing latches: encoder deviations are warnings too.

# Responsibilities
- Clamp targets to the soft limits and produce a **motion plan**: one segment, or overshoot plus return.
- Own the focuser lifecycle as **typestate**: `Focuser<Disconnected>` → `Focuser<Idle>` → `Focuser<Moving>` / `Focuser<Halting>`, plus a transient `PowerLow`. Only valid transitions compile; the runtime wrapper maps Alpaca calls onto them.
- Expose `IsMoving` from the real motion state, not from the request state.
- Apply the reset and profile-switch rules (idle only).

# Relationships
- Upstream of [Motion](motion.md): it hands over motion plans and receives step-count and encoder feedback.
- Downstream of [Alpaca](alpaca.md): Alpaca calls the application service of this context.
- Uses [Configuration & Persistence](configuration-and-persistence.md) for the profile parameters and persisted position.

# Requirements and decisions
- [Focuser behaviour requirements](../requirements/focuser-behaviour.md)
- [Alpaca interface requirements](../requirements/alpaca-interface.md)
- [ADR-0004 step generation](decisions/0004-step-generation.md)
- [ADR-0007 profiles](decisions/0007-profiles-in-one-toml.md)

# Open design questions (P2)
- How a runtime-held typestate machine is wrapped for shared async access: an enum of states, or a state-transition actor task with channels.
- Whether Halting is its own state or a flag within Moving.
- How an interrupted move is surfaced to clients (see REQ-PWR-002).

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
[^conformance-session]: Alpaca conformance decisions, 2026-12-23
