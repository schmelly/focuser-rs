---
type: Requirement
title: Alpaca interface requirements
description: What the firmware's ASCOM Alpaca API, discovery and management endpoints shall provide so that Windows ASCOM clients and INDI can drive the focuser.
tags: [alpaca, ascom, indi, conformu, interface]
status: draft
generated: { by: "human:david", at: "2026-12-13T12:39:52Z" }
sources:
  - id: session-2026-12-13
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
---

This page covers the external, protocol-facing contract of the device. Protocol facts are in [ASCOM Alpaca protocol](../domain/ascom-alpaca-protocol.md) and [IFocuserV4](../domain/ifocuser-v4.md). The design lives in the [Alpaca bounded context](../design/alpaca.md). Several protocol details still need checking against the official spec; see the [open questions](../open-questions/index.md).

# Requirements

## REQ-ALP-001: IFocuserV4 device
The firmware shall expose exactly one Alpaca **Focuser** device that implements IFocuserV4 and the common device members. It is device number 0 by default; the number is configurable as device identity.[^session-2026-12-13]
- *Acceptance:* every IFocuserV4 member answers per spec. `Absolute` is true. `TempCompAvailable` is false. `TempComp` reads false; writing it fails with NotImplemented.

## REQ-ALP-002: ConformU
The device shall pass ASCOM ConformU for the Focuser device type with no errors and no issues.[^session-2026-12-13]
- *Acceptance:* a ConformU report, run over the USB network link, is stored under `wiki-sources/research/` and referenced from the work plan.

## REQ-ALP-003: INDI interoperability
The device shall work with INDI's `indi_alpaca_focuser` driver on Linux.[^session-2026-12-13]
- *Acceptance:* through INDI you can connect, read the position, make absolute moves, halt and disconnect. The driver's exact expectations are an open question.

## REQ-ALP-004: Discovery
The device shall answer Alpaca UDP discovery on port 32227 on every active network interface. The answer carries its HTTP API port.[^session-2026-12-13]
- *Acceptance:* the ASCOM discovery in N.I.N.A. / ConformU finds the device over the USB link without the user typing an IP address.

## REQ-ALP-005: Management API
The device shall implement the Alpaca management API: `apiversions`, `description` and `configureddevices`. `UniqueID` is stable across reboots.[^session-2026-12-13]

## REQ-ALP-006: Protocol conformance details
The device shall:
- treat parameter names case-insensitively
- read PUT parameters from the form-encoded body and GET parameters from the query string
- echo `ClientTransactionID` and return a monotonically increasing `ServerTransactionID` on every response, error responses included
- report errors with the Alpaca error number and message, using:
  - NotConnected for device members while disconnected, except those the spec allows
  - InvalidValue for out-of-range arguments
  - InvalidOperation for operations not allowed in the current state[^session-2026-12-13]

## REQ-ALP-007: Move validation
`Move` shall reject a target outside `0..=MaxStep` with InvalidValue instead of clamping it. It shall reject a distance larger than `MaxIncrement` with InvalidValue.[^session-2026-12-13]

## REQ-ALP-008: Custom actions
`SupportedActions` shall list these actions, and `Action` shall implement them:
- `ResetPosition` (see [REQ-FOC-004](focuser-behaviour.md))
- `SetProfile <name>` (see [REQ-CFG-004](configuration.md))
- `RebootToBootloader` (see [REQ-DEV-003](device-management.md))[^session-2026-12-13]

## REQ-ALP-009: Setup page (`deferred`)
The device shall serve an Alpaca `/setup` page for runtime configuration. This is deferred; the [TOML configuration](configuration.md) covers it for now.[^session-2026-12-13]

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
