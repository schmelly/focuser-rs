---
type: Domain Concept
title: INDI indi_alpaca_focuser client
description: How INDI's indi_alpaca_focuser driver connects to, polls and commands an Alpaca focuser, how strictly it parses responses, and which client bugs a server has to live with.
tags: [indi, alpaca, linux, client]
status: draft
generated: { by: "human:david", at: "2026-12-23T18:26:45Z" }
sources:
  - id: indi-report
    resource: ../../wiki-sources/research/indi-alpaca-focuser.md
    title: Research report on the INDI indi_alpaca_focuser client (2026-12-23)
  - id: indi-repo
    resource: https://github.com/indilib/indi
    title: indilib/indi upstream repository
---

These facts come from reading the source of driver version 1.0 at commit `f6aac5a`. Nothing was run.[^indi-report][^indi-repo] The driver first appears in INDI v2.2.0, but builds with its HTTP library linked only from v2.2.1. TempComp support came with v2.2.4.[^indi-report]

# Finding the device

* The driver does **not** use Alpaca discovery or the management API.
* The user enters host and port by hand. The defaults are `alpaca.local` and `32323`.
* The device number is fixed at **0**.[^indi-report]

# Request sequence

All paths are under `/api/v1/focuser/0`.[^indi-report]

| Phase | Requests |
|---|---|
| Connect | A bare TCP connection, then `GET connected`, `PUT connected` (`Connected=true`), and `GET` of `description`, `driverinfo`, `driverversion`, `interfaceversion`, `maxstep`, `position`, `temperature`, `absolute`, `tempcompavailable`. Only a failure of the TCP connection or of the two `connected` requests makes the connect fail. |
| Idle, every 500 ms by default | `GET temperature` |
| After a move, every 500 ms by default | `GET temperature`, `GET ismoving`, `GET position` |
| Move | `PUT move` (`Position=<n>`) |
| Abort | `PUT halt` |
| Disconnect | `PUT connected` (`Connected=false`); the result is ignored |

`tempcomp` is used only if `tempcompavailable` is true. The driver never calls `name`, `maxincrement`, `stepsize`, `supportedactions`, `action`, the `command*` members, `connect`, `disconnect`, `connecting` or `devicestate`. Vendor endpoints and custom actions therefore cannot affect it.[^indi-report]

# Transport

* **An idle extra connection.** The bare TCP connection from the connect phase stays open and silent while HTTP requests use other connections. Disconnecting in INDI does not close it. A server that handles only one connection at a time would therefore not answer the first request (inferred from the code).
* Each HTTP request uses a new connection with `Connection: close`. Requests are sequential and are not retried.
* Timeouts are 5 s to connect and 10 s to read.
* GET requests carry no parameters, so neither `ClientID` nor `ClientTransactionID`.
* PUT requests carry a form-encoded body with `ClientID=1` and an increasing `ClientTransactionID`.[^indi-report]

# Response parsing

* Any HTTP status other than 200 is a failure, and the body is ignored.
* A non-zero `ErrorNumber` is a failure; `ErrorMessage` is logged. The transaction IDs are not checked.
* `Value` must have the right JSON type. Booleans must be `true` or `false`, and numeric members must be JSON numbers. A wrong type raises an exception that the driver does not catch, which probably ends the driver process (inferred).[^indi-report]

# Known client behaviour and bugs

| Situation | Effect in INDI |
|---|---|
| `temperature` is not implemented | Connecting works, but every poll logs a warning. A temperature of 0 is shown. |
| `ismoving` is false right after `move` | The move is reported as complete too early (inferred). |
| Abort | The position is not read again, so the display stays at the last polled value until the next move. |
| One failed `ismoving` or `position` poll during a move | The move can stay "Busy", because polling of the move ends. |
| The device is moved by another client | The position is not updated, because it is not polled when idle. |
| `MaxStep` above 100000 | Targets above 100000 are rejected in INDI unless its own limit is raised. |
| The device reboots | The driver never sends `Connected=true` again. The user has to reconnect if the device answers NotConnected (inferred). |

All of these are from the report.[^indi-report]

# Related

[ASCOM Alpaca protocol](ascom-alpaca-protocol.md), [IFocuserV4](ifocuser-v4.md), [REQ-ALP-003](../requirements/alpaca-interface.md), [remaining questions](../open-questions/indi-alpaca-focuser-requirements.md).

[^indi-report]: Research report on the INDI indi_alpaca_focuser client (2026-12-23)
[^indi-repo]: https://github.com/indilib/indi (analysed commit f6aac5adba4efa934291dbcd5b86bb5af32c519f)
