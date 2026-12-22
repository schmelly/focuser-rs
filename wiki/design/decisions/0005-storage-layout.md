---
type: Decision
title: "ADR-0005: Raw TOML partition for config, sequential-storage for runtime state"
description: The configuration TOML lives in its own raw flash partition, while frequently changing state (position per profile, active profile) lives in a wear-levelled sequential-storage key-value partition.
tags: [adr, persistence, flash, toml, sequential-storage]
generated: { by: "human:david", at: "2026-12-13T12:39:52Z" }
sources:
  - id: session-2026-12-13
    resource: ../../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
---

**Status:** accepted on 2026-12-13.[^session-2026-12-13]

# Context
- **Flash limits:** flash is erased in 4 KB sectors, which wear out after roughly 100k erases. Power loss during an erase or write corrupts the sector.
- **Config:** changes rarely and should be easy to replace from the host.
- **Position:** changes after every move, hundreds of times per night.

# Decision
- **Config partition:** raw. It holds the TOML text, written with `espflash write-bin` and later with `PUT /x/config`.
- **State partition:** a key-value store using `sequential-storage`. Each save is an appended record, erases happen only when a page is full, and the last good value survives power loss. It holds the position for each profile and the active-profile override.
- Both are entries in a custom partition table.[^session-2026-12-13]

# Consequences
- The partition table is part of the firmware build. Changing its layout is a breaking change for stored data.
- Choosing a no_std TOML parser is an open fact for P1. If no crate fits, the fallback is a minimal parser for a flat subset of TOML.

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
