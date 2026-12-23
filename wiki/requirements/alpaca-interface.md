---
type: Requirement
title: Alpaca interface requirements
description: What the firmware's ASCOM Alpaca API, discovery and management endpoints shall provide so that Windows ASCOM clients and INDI can drive the focuser.
tags: [alpaca, ascom, indi, conformu, interface]
status: draft
generated: { by: "human:david", at: "2026-12-23T18:42:54Z" }
sources:
  - id: session-2026-12-13
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
  - id: indi-report
    resource: ../../wiki-sources/research/indi-alpaca-focuser.md
    title: Research report on the INDI indi_alpaca_focuser client (2026-12-23)
  - id: ascom-report
    resource: ../../wiki-sources/research/ascom-alpaca-spec.md
    title: Research report on the official ASCOM Alpaca and IFocuserV4 sources (2026-12-23)
  - id: conformance-session
    resource: ../../wiki-sources/sessions/2026-12-23-alpaca-conformance.md
    title: Alpaca conformance decisions, 2026-12-23
---

This page covers the external, protocol-facing contract of the device. Protocol facts are in [ASCOM Alpaca protocol](../domain/ascom-alpaca-protocol.md) and [IFocuserV4](../domain/ifocuser-v4.md). The design lives in the [Alpaca bounded context](../design/alpaca.md). Both were checked against the official sources.[^ascom-report]

# Requirements

## REQ-ALP-001: IFocuserV4 device
The firmware shall expose exactly one Alpaca **Focuser** device that implements IFocuserV4 and the common device members.[^session-2026-12-13] Its device number is fixed at 0, the only number INDI can address.[^conformance-session][^indi-report]
- *Acceptance:* every IFocuserV4 member answers per spec. `Absolute` is true. `TempCompAvailable` is false. `TempComp` reads false; writing it fails with NotImplemented.

## REQ-ALP-002: ConformU
The device shall pass ASCOM ConformU for the Focuser device type with no errors and no issues.[^session-2026-12-13]
- *Acceptance:* a ConformU report, run over the USB network link, is stored under `wiki-sources/research/` and referenced from the work plan.

## REQ-ALP-003: INDI interoperability
The device shall work with INDI's `indi_alpaca_focuser` driver on Linux.[^session-2026-12-13]
- *Acceptance:* through INDI you can connect, read the position, make absolute moves, halt and disconnect. What the driver requests and expects is described in [INDI indi_alpaca_focuser client](../domain/indi-alpaca-focuser.md).[^indi-report]

## REQ-ALP-004: Discovery
The device shall answer Alpaca UDP discovery on port 32227 on every active network interface. The answer carries its HTTP API port.[^session-2026-12-13]
- *Acceptance:* the ASCOM discovery in N.I.N.A. / ConformU finds the device over the USB link without the user typing an IP address.

## REQ-ALP-005: Management API
The device shall implement the Alpaca management API: `apiversions`, `description` and `configureddevices`. `UniqueID` is stable across reboots.[^session-2026-12-13]

## REQ-ALP-006: Protocol conformance details
The device shall:
- treat GET parameter names case-insensitively
- require the exact documented casing for PUT parameter names: a wrongly cased member parameter counts as missing and gives HTTP 400, and a wrongly cased `ClientID` or `ClientTransactionID` is ignored[^conformance-session]
- read PUT parameters from the form-encoded body and GET parameters from the query string
- echo `ClientTransactionID` and return a monotonically increasing `ServerTransactionID` on every response, error responses included
- report errors with the Alpaca error number and message, using:
  - NotConnected for device members while disconnected, except those the spec allows
  - InvalidValue for invalid arguments; a `Move` beyond the limits is not an error (REQ-ALP-007)
  - InvalidOperation for operations not allowed in the current state[^session-2026-12-13]

## REQ-ALP-007: Move limits
A `Move` to a target outside `0..=MaxStep` shall succeed, stop at the nearer limit and log a warning. It shall not return an error.[^conformance-session] `MaxIncrement` shall always equal `MaxStep` and is not configurable.[^conformance-session] The soft limits themselves are defined in [REQ-FOC-009](focuser-behaviour.md).
- *Acceptance:* with the focuser at 5, `Move(-10)` returns success and ends at `Position` 0. `Move(MaxStep + 10)` ends at `MaxStep`. ConformU reports no issue for either.

## REQ-ALP-008: Custom actions
`SupportedActions` shall list these actions, and `Action` shall implement them:
- `ResetPosition` (see [REQ-FOC-004](focuser-behaviour.md))
- `SetProfile <name>` (see [REQ-CFG-004](configuration.md))
- `RebootToBootloader` (see [REQ-DEV-003](device-management.md))[^session-2026-12-13]

## REQ-ALP-009: Static setup page
The device shall serve a small static HTML page at `/setup` and `/setup/v1/focuser/0/setup`. It names the device, manufacturer and firmware version, and says that the device is configured through the [TOML file](configuration.md).[^conformance-session]

## REQ-ALP-010: Editing settings on the setup page (`deferred`)
Changing the configuration on the setup page is deferred.[^session-2026-12-13][^conformance-session]

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
[^indi-report]: Research report on the INDI indi_alpaca_focuser client (2026-12-23)
[^ascom-report]: Research report on the official ASCOM Alpaca and IFocuserV4 sources (2026-12-23)
[^conformance-session]: Alpaca conformance decisions, 2026-12-23
