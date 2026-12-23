---
type: Domain Concept
title: "ASCOM IFocuserV4 interface"
description: Focuser and common device members of the ASCOM IFocuserV4 interface with their semantics, disconnected behaviour and ConformU checks, taken from the official sources.
tags: [ascom, alpaca, focuser, ifocuserv4, conformu]
status: draft
generated: { by: "human:david", at: "2026-12-23T18:28:24Z" }
sources:
  - id: ascom-report
    resource: ../../wiki-sources/research/ascom-alpaca-spec.md
    title: Research report on the official ASCOM Alpaca and IFocuserV4 sources (2026-12-23)
---

These facts were checked on 2026-12-23 against ASCOM Master Interfaces 1.1.0 (28 October 2026) and the source of ConformU.[^ascom-report] HTTP rules and error numbers are on the [Alpaca protocol](ascom-alpaca-protocol.md) page.

IFocuserV4 came with ASCOM Platform 7. `InterfaceVersion` must be 4. Compared with V3 it adds `Connect`, `Disconnect`, `Connecting` and `DeviceState`, and deprecates writing `Connected` and the `Command*` members.[^ascom-report]

# Focuser members

All of them return NotConnected (0x407) while disconnected.[^ascom-report]

| Member | HTTP | Semantics |
|---|---|---|
| `absolute` | GET bool | True for an absolute focuser. |
| `ismoving` | GET bool | Must be true when `move` returns, unless the focuser is already at the target. False once the target is reached and motion has stopped. |
| `maxincrement` | GET int | Maximum number of steps allowed in one move. |
| `maxstep` | GET int | The focuser can step between 0 and `MaxStep`. |
| `position` | GET int | Current position. May pass through the target before settling, so clients must not use it to detect completion. |
| `stepsize` | GET double | Microns. May be not implemented. |
| `tempcomp` | GET, PUT bool | If compensation is unavailable: reads false, and writing gives NotImplemented. |
| `tempcompavailable` | GET bool | |
| `temperature` | GET double | Degrees Celsius. May be not implemented. |
| `halt` | PUT | "Immediately stop any focuser motion". Synchronous and "must be short-lived". Whether it may decelerate is not stated. |
| `move` | PUT `Position` int | Asynchronous. For an absolute focuser, `Position` is the target. |

All from the report.[^ascom-report]

**Move beyond the limits.** The focuser "will automatically stop at the limit". Version 1.1.0 of the Master Interfaces removed the earlier requirement to raise InvalidValue. The general async FAQ still names an out-of-range request as a reason to raise.[^ascom-report]

**Not specified:** a distance above `MaxIncrement` on an absolute focuser, and a `move` while already moving.[^ascom-report]

# Common members

| Member | NotConnected while disconnected? | Notes |
|---|---|---|
| `connected` (GET, PUT) | no | Must still accept writes. Repeating the same value must not fail. |
| `connect`, `disconnect` (PUT) | no | Return at once. `connecting` is true until the operation is complete. |
| `connecting` | no | |
| `devicestate` | no | See below. |
| `driverinfo`, `driverversion`, `interfaceversion`, `name`, `supportedactions` | no | `driverversion` has the form "n.n". |
| `description` | **yes** | At most 64 characters. |
| `action`, `commandblind`, `commandbool`, `commandstring` | yes | Action names are case-insensitive. |

All from the report.[^ascom-report]

# DeviceState

`devicestate` returns an array of `{Name, Value}`. For a focuser the names are `IsMoving`, `Position`, `Temperature` and `TimeStamp` (ISO 8601 with a trailing `Z`). Names are case-sensitive. Values that are unavailable are left out. Extra names are an issue in ConformU.[^ascom-report]

# What ConformU checks for a focuser

* `MaxIncrement` is at least 1 and at most `MaxStep`.
* **Halt:** it starts a move, waits 300 ms, calls `Halt` and reads `IsMoving` once, right after `Halt` returns. True is an issue.
* **Limits:** a move to up to 10 steps below 0 or above `MaxStep` must not return any error. The focuser must end at the limit.
* Each move ends within 2 steps of the target and takes at most 60 s (defaults).
* It does not test a distance above `MaxIncrement` or NotConnected errors for focusers.[^ascom-report]

# Related

[Alpaca protocol](ascom-alpaca-protocol.md), [focuser requirements](../requirements/focuser-behaviour.md), [Alpaca requirements](../requirements/alpaca-interface.md).

[^ascom-report]: Research report on the official ASCOM Alpaca and IFocuserV4 sources (2026-12-23)
