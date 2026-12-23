---
type: Open Question
title: "Points the official ASCOM specification leaves open"
description: The official ASCOM sources contradict each other or say nothing on some points, so the firmware needs a chosen behaviour for each.
tags: [ascom, alpaca, spec, p2]
status: draft
generated: { by: "human:david", at: "2026-12-23T18:28:24Z" }
sources:
  - id: ascom-report
    resource: ../../wiki-sources/research/ascom-alpaca-spec.md
    title: Research report on the official ASCOM Alpaca and IFocuserV4 sources (2026-12-23)
---

The Alpaca and IFocuserV4 facts have been checked against the official sources. The results are in [ASCOM Alpaca protocol](../domain/ascom-alpaca-protocol.md) and [IFocuserV4](../domain/ifocuser-v4.md).[^ascom-report]

# Question

What shall the firmware do where the spec is silent or contradicts itself?[^ascom-report]

* `Move` while the focuser is already moving.
* Discovery datagrams with trailing bytes, or with a version other than `1`.
* Invalid values for `ClientID` and `ClientTransactionID`. ConformU accepts HTTP 200 or 400 by default.

# How to resolve

Choose a behaviour for each point in the P2 requirements review.

[^ascom-report]: Research report on the official ASCOM Alpaca and IFocuserV4 sources (2026-12-23)
