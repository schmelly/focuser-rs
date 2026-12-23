---
type: Open Question
title: indi_alpaca_focuser behaviour on real hardware
description: The indi_alpaca_focuser client has been analysed from source, but its behaviour against the firmware and in KStars/Ekos is untested.
tags: [indi, alpaca, linux, client]
sources:
  - id: setup-session
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session 2026-12-13
  - id: indi-report
    resource: ../../wiki-sources/research/indi-alpaca-focuser.md
    title: Research report on the INDI indi_alpaca_focuser client (2026-12-23)
generated:
  by: "human:david"
  at: "2026-12-23T18:42:54Z"
status: draft
---

# Question

Does `indi_alpaca_focuser` work with the firmware over the USB network link, as [REQ-ALP-003](../requirements/alpaca-interface.md) demands?[^setup-session] What the client requests and expects is known from its source; see [INDI indi_alpaca_focuser client](../domain/indi-alpaca-focuser.md).[^indi-report]

These points could not be settled from the source:[^indi-report]

* How KStars/Ekos shows a move that stays "Busy", and the repeated temperature warnings.
* Whether a wrong JSON type really ends the driver process.
* Which INDI version the owner's Linux distribution ships. The driver needs at least v2.2.1.

# How to resolve

Check the INDI version on the Linux host, then test against the firmware on hardware (P6).

[^setup-session]: Setup elicitation session, Q8 item 1 and Q12.
[^indi-report]: Research report on the INDI indi_alpaca_focuser client (2026-12-23)
