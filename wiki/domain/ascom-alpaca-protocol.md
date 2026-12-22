---
type: Domain Concept
title: ASCOM Alpaca protocol (as known)
description: Discovery, management API, URL scheme, parameter conventions, transaction IDs, error shape and HTTP usage of ASCOM Alpaca, as reported by research; the official specification has not yet been checked.
tags: [ascom, alpaca, protocol, http, discovery]
sources:
  - id: rasa-report
    resource: ../../wiki-sources/research/rasa-focuser.md
    title: rasa_focuser analysis report (2026-12-13)
  - id: usb-report
    resource: ../../wiki-sources/research/usb-ncm.md
    title: USB CDC-NCM on ESP32-S3 fact-finding report (2026-12-13)
  - id: rasa-repo
    resource: https://github.com/schmelly/rasa_focuser
    title: schmelly/rasa_focuser upstream repository
generated:
  by: "human:david"
  at: "2026-12-13T12:42:11Z"
status: draft
---

# Status of this page


**The official ASCOM Alpaca specification has NOT been checked.** Everything below is reconstructed from a research report on the owner's previous firmware, which itself states that its knowledge of the spec "from memory" (the spec was not fetched).[^rasa-report] The analysed upstream code is at the repository below.[^rasa-repo] Verifying against ascom-standards.org is a P1 task, tracked in [Verify Alpaca/IFocuserV4 against the official spec](../open-questions/verify-alpaca-ifocuserv4-spec.md). Treat every statement as unverified until then.

# Discovery

* UDP port 32227. A client broadcasts the text `alpacadiscovery1` (to 255.255.255.255 or a subnet broadcast address); the device replies unicast to the sender with JSON `{"AlpacaPort": 80}`, where the value is the HTTP port of the device.[^usb-report]
* The previous firmware listened on 32227, replied only to broadcast packets whose payload equalled `alpacadiscovery1`, and answered `{"AlpacaPort":80}`. It compared the payload without length checking, so trailing bytes made it fail (a fragility, not a spec requirement).[^rasa-report]
* Whether discovery broadcasts arrive over a point-to-point USB-NCM link with embassy-net is untested: see [Alpaca discovery over the NCM link](../open-questions/alpaca-discovery-over-ncm.md).

# Management API

| Endpoint | Content (as implemented by the previous firmware) |
|---|---|
| `GET /management/apiversions` | `Value` is a list of supported Alpaca API versions; the report states the spec expects `[1]` for v1 (the old firmware wrongly listed 1..7).[^rasa-report] |
| `GET /management/v1/description` | ServerName, Manufacturer, ManufacturerVersion, Location. |
| `GET /management/v1/configureddevices` | List of devices with DeviceName, DeviceType, DeviceNumber, UniqueID. |

Per the report, the management description and configureddevices responses carry `Value` plus transaction IDs only (no ErrorNumber/ErrorMessage required); extra error fields are harmless.[^rasa-report]

# URL scheme

* Device API: `/api/v1/<devicetype>/<devicenumber>/<member>`, for example `/api/v1/focuser/0/position`; all lowercase paths.[^rasa-report]
* A setup page is expected at `/setup` and `/setup/v1/focuser/0/setup` (the old firmware only returned a stub).[^rasa-report]
* Required common members that must exist for every device (report): `action`, `commandblind`, `commandbool`, `commandstring`, `connected`, `description`, `driverinfo`, `driverversion`, `interfaceversion`, `name`, `supportedactions`. Unsupported Action/Command members should answer with error 0x40C (not implemented), according to the report.[^rasa-report]

# Parameter conventions

* Parameter names are case-insensitive (ConformU is reported to test lowercase `position=`).[^rasa-report]
* GET requests carry parameters in the query string; PUT requests carry parameters in the form-encoded body (the old firmware read only the form body and so also ignored the query-string `ClientTransactionID` on GET, a bug).[^rasa-report]
* Booleans parsed in the old firmware: `0`, `1`, `true`, `false`, case-insensitive.[^rasa-report]
* Malformed requests: the old firmware answered HTTP 400 with a plain-text body, which the report judges acceptable per spec; unknown routes returned 404; no 405 handling.[^rasa-report]

# Transaction IDs

Each request may carry `ClientTransactionID` (unsigned integer) which the server echoes; the server adds its own `ServerTransactionID`, a counter incremented per response.[^rasa-report] The old firmware also validated `ClientID` as uint32 but did not use it.[^rasa-report]

# Response shape and errors

JSON body of a device response: `{"Value": x, "ErrorNumber": 0, "ErrorMessage": "", "ClientTransactionID": n, "ServerTransactionID": n}`. For PUT methods the same without `Value`.[^rasa-report]

| ErrorNumber | Meaning (per report) |
|---|---|
| 0x400 | Not implemented (for example `temperature` and `tempcomp` PUT on a focuser without temperature support). |
| 0x401 | InvalidValue, for example Move target out of range (the old firmware clamped silently instead). |
| 0x402 | InvalidOperation. |
| 0x407 | NotConnected; position, ismoving and similar members should return it while disconnected. |
| 0x40C | Action/command not implemented (reported for `action` and `command*`). |
| 0x500 | UnspecifiedError (catch-all). |

HTTP status usage reported: ASCOM-level errors (for example not implemented) are returned with HTTP 200 and the error in the JSON body; HTTP 400 is acceptable for malformed requests.[^rasa-report] The old firmware also omitted transaction IDs on its not-connected responses, which is a deviation.[^rasa-report]

# Related

[IFocuserV4 members](ifocuser-v4.md), [legacy firmware lessons](legacy-cpp-firmware.md).

[^rasa-report]: rasa_focuser analysis report; spec statements in it are from memory and flagged unverified (section 6).
[^usb-report]: USB CDC-NCM report, section 5 (Alpaca discovery).
[^rasa-repo]: https://github.com/schmelly/rasa_focuser (analysed commit 9ac23ac).
