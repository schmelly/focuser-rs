---
type: Domain Concept
title: ASCOM IFocuserV4 interface (as known)
description: Focuser and common device members of the ASCOM focuser interface and their semantics as reported by research, plus the newer Connect/Disconnect/DeviceState members; unverified against the official spec.
tags: [ascom, alpaca, focuser, ifocuserv4]
sources:
  - id: rasa-report
    resource: ../../wiki-sources/research/rasa-focuser.md
    title: rasa_focuser analysis report (2026-12-13)
  - id: rasa-repo
    resource: https://github.com/schmelly/rasa_focuser
    title: schmelly/rasa_focuser upstream repository
generated:
  by: "human:david"
  at: "2026-12-13T12:42:11Z"
status: draft
---

**Unverified.** The research report wrote the member list from memory and did not fetch the ASCOM spec.[^rasa-report][^rasa-repo] See [Verify Alpaca/IFocuserV4 against the official spec](../open-questions/verify-alpaca-ifocuserv4-spec.md). HTTP transport rules are on [the Alpaca protocol page](ascom-alpaca-protocol.md).

IFocuserV3 belongs to Platform 6.x; IFocuserV4 was added in Platform 7 (reported). The reported interface version for IFocuserV4 is 4; the old firmware returned 7, which the report calls an inaccuracy.[^rasa-report]

# Focuser members

| Member | Kind | Semantics as known |
|---|---|---|
| `Absolute` | property, bool | True for an absolute-position focuser (the old firmware returned true). |
| `IsMoving` | property, bool | True while the focuser is moving; should reflect the motor, not a state flag (lesson from the old firmware, which derived it from a state enum). |
| `MaxIncrement` | property, int | Largest single move increment; old firmware reported 1600 but did not enforce it. |
| `MaxStep` | property, int | Maximum position; old firmware reported 9600. |
| `Position` | property, int | Current position in steps. |
| `StepSize` | property, double | Step size in microns (old firmware: 0.46875). |
| `TempComp` | property, bool (get/set) | Temperature compensation on/off; setting it when unavailable returns 0x400. |
| `TempCompAvailable` | property, bool | Whether compensation exists. |
| `Temperature` | property, double | Temperature; returns 0x400 when no sensor. |
| `Halt()` | method | Stop motion immediately (the old firmware's version decelerated). |
| `Move(Position)` | method | Absolute move to Position; out-of-range should give InvalidValue 0x401 (old firmware clamped instead).[^rasa-report] |

# Common device members

`Action`, `CommandBlind`, `CommandBool`, `CommandString`, `Connected` (get/set), `Description`, `DriverInfo`, `DriverVersion`, `InterfaceVersion`, `Name`, `SupportedActions`.[^rasa-report] Members other than connection management should return NotConnected (0x407) while disconnected.[^rasa-report] `Connected` should report the true state (the old firmware returned it inverted).[^rasa-report]

# Newer members (Platform 7 / ICommonV3)

`Connect`, `Disconnect`, `Connecting`, `DeviceState` were reported as additions; the old firmware lacked all of them.[^rasa-report] Exact semantics (asynchronous connect, DeviceState list contents) are not covered by the sources and stay unverified.

[^rasa-report]: rasa_focuser analysis report, sections 2 and 6.
[^rasa-repo]: https://github.com/schmelly/rasa_focuser (commit 9ac23ac).
