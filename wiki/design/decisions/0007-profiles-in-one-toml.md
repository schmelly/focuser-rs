---
type: Decision
title: "ADR-0007: Telescope profiles in one TOML file"
description: All telescope-specific settings live in named profiles inside one TOML file, with an active profile switchable at runtime and a persisted position per profile.
tags: [adr, configuration, profiles]
generated: { by: "human:david", at: "2026-12-13T12:39:52Z" }
sources:
  - id: session-2026-12-13
    resource: ../../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
---

**Status:** accepted on 2026-12-13.[^session-2026-12-13]

# Context
The owner moves the focuser between a Celestron RASA 8 and an EdgeHD 8. They need different travel ranges, backlash settings and possibly different currents.[^session-2026-12-13]

# Decision
- **Layout:** one TOML file with device-wide sections and `[profiles.<name>]` tables. The first two profiles are `rasa8` and `edgehd8`.
- **Switching:** with `SetProfile` or `PUT /x/profile`, while idle only, and it takes effect live.
- **Persistence:** the selected profile and each profile's position are stored as described in [ADR-0005](0005-storage-layout.md).
- **Celestron profiles:** a comment maps `inward`/`outward` to knob `cw`/`ccw`.[^session-2026-12-13]

# Consequences
- **Validation:** the config schema validates every profile at boot, not only the active one.
- **Mounting:** if the knob was turned while the focuser was off the scope, the user runs `ResetPosition` after mounting.

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
