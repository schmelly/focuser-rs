---
type: Bounded Context
title: "Configuration & Persistence"
description: Generic subdomain that loads and validates the TOML configuration with profiles and persists runtime state (positions, active profile) in flash.
tags: [bounded-context, configuration, persistence, toml, flash]
status: draft
generated: { by: "human:david", at: "2026-12-13T12:39:52Z" }
sources:
  - id: session-2026-12-13
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
---

**Subdomain type:** Generic. This page is a stub from project setup, to be elaborated in P2 (requirements and design).[^session-2026-12-13]

This context owns the flash partition layout and the typed configuration model. It parses and validates the TOML partition at boot and offers the active profile to other contexts. It persists runtime state with `sequential-storage`.

# Ubiquitous language
- **Config**: device-wide settings plus `profiles`.
- **Profile**: per-telescope settings (`rasa8`, `edgehd8`).
- **Active profile**: from the TOML, overridden by the persisted selection.
- **Runtime state**: position per profile.

# Responsibilities
- Partition table definition.
- TOML parsing into typed structs; validation; fallback to built-in defaults with warnings.
- Key-value persistence of positions and the active profile.

# Relationships
- Supplies [Focuser](focuser.md), [Motion](motion.md), [Network](network.md) and [Board & Power](board-and-power.md).

# Requirements and decisions
- [Configuration requirements](../requirements/configuration.md)
- [ADR-0005 storage layout](decisions/0005-storage-layout.md)
- [ADR-0007 profiles](decisions/0007-profiles-in-one-toml.md)

# Open design questions (P2)
- Which no_std TOML parser to use (an open fact for P1).
- When to save the position: only at motion stop, or also periodically during long moves.

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
