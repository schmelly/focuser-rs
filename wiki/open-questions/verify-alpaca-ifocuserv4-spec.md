---
type: Open Question
title: Verify Alpaca and IFocuserV4 details against the official ASCOM spec
description: Alpaca protocol and IFocuserV4 facts are written from memory in a research report and must be checked on ascom-standards.org.
tags: [ascom, alpaca, spec, p1]
sources:
  - id: rasa-report
    resource: ../../wiki-sources/research/rasa-focuser.md
    title: rasa_focuser analysis report (2026-12-13)
generated:
  by: "human:david"
  at: "2026-12-13T12:42:11Z"
status: draft
---

# Question

Do the discovery, management, URL, parameter, transaction ID, error code and HTTP status statements, and the IFocuserV4 member list and interface version, match the official ASCOM and Alpaca specifications (including Platform 7 Connect/Disconnect/Connecting/DeviceState)?

# Why it matters

The research report states that the ASCOM spec was not fetched and its knowledge is from memory.[^rasa-report] The requirement pages and ConformU conformance rest on these facts. This is a P1 task.

# How to resolve

Read the official sources at ascom-standards.org (Alpaca API reference, IFocuserV3/V4 definitions, error code table, ConformU documentation); correct the two domain pages and remove the unverified marks.

# Blocks

[ASCOM Alpaca protocol](../domain/ascom-alpaca-protocol.md), [IFocuserV4](../domain/ifocuser-v4.md).

[^rasa-report]: rasa_focuser analysis report, section 6.
