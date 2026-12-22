---
type: Open Question
title: indi_alpaca_focuser behaviour and requirements
description: What the INDI indi_alpaca_focuser client expects from an Alpaca server is not yet researched.
tags: [indi, alpaca, linux, client]
sources:
  - id: setup-session
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session 2026-12-13
generated:
  by: "human:david"
  at: "2026-12-13T12:42:11Z"
status: draft
---

# Question

Which Alpaca endpoints, discovery behaviour, parameter styles and error handling does `indi_alpaca_focuser` rely on, and does it tolerate the planned deviations (for example custom `/x/` endpoints and actions)?

# Why it matters

The owner requires the firmware to work with INDI `indi_alpaca_focuser` on Linux as well as pass ConformU for Windows clients.[^setup-session] None of the research reports analysed that client.

# How to resolve

Research the client's source and documentation (a separate research report), then test against the firmware over the NCM link on Linux.

# Blocks

[ASCOM Alpaca protocol](../domain/ascom-alpaca-protocol.md), [IFocuserV4](../domain/ifocuser-v4.md).

[^setup-session]: Setup elicitation session, Q8 item 1 and Q12.
