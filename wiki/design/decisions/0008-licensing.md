---
type: Decision
title: "ADR-0008: MIT OR Apache-2.0 with permissive-only dependencies"
description: The project is dual-licensed MIT OR Apache-2.0, dependencies are restricted to compatible licenses via cargo-deny, and algorithms are written from first principles.
tags: [adr, licensing, cargo-deny]
generated: { by: "human:david", at: "2026-12-13T12:39:52Z" }
sources:
  - id: session-2026-12-13
    resource: ../../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
---

**Status:** accepted on 2026-12-13.[^session-2026-12-13]

# Decision
- **License:** the project is licensed `MIT OR Apache-2.0`. The repository has `LICENSE-MIT` and `LICENSE-APACHE` files, and every crate sets `license = "MIT OR Apache-2.0"`.
- **Dependencies:** `cargo-deny` allows only MIT, Apache-2.0, BSD-2/3-Clause, ISC, Zlib and Unicode licenses, extended only by an explicit decision.
- **Algorithms:** motion, ramp and protocol algorithms are written from first principles. [^session-2026-12-13]

# Consequences
`cargo deny check licenses` runs as part of the standard checks from P4 onward.

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
