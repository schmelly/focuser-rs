---
type: Domain Concept
title: "ASCOM Alpaca protocol"
description: Discovery, management API, URL scheme, parameter conventions, transaction IDs, error numbers and HTTP usage of ASCOM Alpaca, checked against the official sources, plus the protocol checks ConformU runs.
tags: [ascom, alpaca, protocol, http, discovery, conformu]
status: draft
generated: { by: "human:david", at: "2026-12-23T18:28:24Z" }
sources:
  - id: ascom-report
    resource: ../../wiki-sources/research/ascom-alpaca-spec.md
    title: Research report on the official ASCOM Alpaca and IFocuserV4 sources (2026-12-23)
---

These facts were checked on 2026-12-23 against the Alpaca API Reference v12, the OpenAPI files on ascom-standards.org and the source of ConformU.[^ascom-report] Member semantics are on the [IFocuserV4](ifocuser-v4.md) page.

# Discovery

* The client sends the 16 ASCII bytes `alpacadiscovery1` to UDP port 32227 as an IPv4 broadcast. The last byte is the version. Bytes 16 to 63 are reserved.
* The device answers the sender by unicast with JSON such as `{"AlpacaPort": 80}`, the port of its HTTP API.
* The spec says the discovery port must be configurable by the user.
* IPv6 discovery (multicast group `ff12::a1:9aca`) is optional.
* How to treat trailing bytes is not specified. ASCOM's own responder accepts any datagram that contains `alpacadiscovery1`.[^ascom-report]

Whether broadcasts arrive over the USB link is a separate [open question](../open-questions/alpaca-discovery-over-ncm.md).

# Management API

| Endpoint | `Value` |
|---|---|
| `GET /management/apiversions` | Integer array of supported Alpaca API versions: `[1]` |
| `GET /management/v1/description` | `ServerName`, `Manufacturer`, `ManufacturerVersion`, `Location` (strings) |
| `GET /management/v1/configureddevices` | Array of `DeviceName`, `DeviceType`, `DeviceNumber`, `UniqueID` |

The responses contain `Value` and the two transaction IDs, but no error fields. `UniqueID` must be globally unique, must never change, and must be the same on every network interface. A UUID is recommended.[^ascom-report]

# URLs

* Device API: `/api/v1/<device_type>/<device_number>/<member>`. Paths are case-sensitive and all lowercase.
* `/setup` should exist. `/setup/v1/<device_type>/<device_number>/setup` "must be implemented, even if the response to the user is that the device is not configurable". Both return HTML.[^ascom-report]

# Parameters

| Topic | Rule |
|---|---|
| Location | GET: query string. PUT: form-encoded body. |
| Names on GET | Case-insensitive. |
| Names on PUT | Clients must use the exact documented casing (API Reference 2.2.3). The OpenAPI introduction contradicts this and calls all names case-insensitive. ConformU enforces the strict rule; see below. |
| Booleans | `true` or `false` in any casing. `0` and `1` are not listed. |
| Numbers | Decimal point `.`, no thousands separators. |
| Unknown parameters | Must not cause an error. |
| `ClientID`, `ClientTransactionID` | Optional, unsigned 32-bit. The sources disagree on whether 0 is allowed. The response to an invalid value is not specified. |

All from the report.[^ascom-report]

# Responses

* The JSON keys are `Value` (only for members with output), `ClientTransactionID`, `ServerTransactionID`, `ErrorNumber` and `ErrorMessage`. Keys are case-sensitive.
* `ClientTransactionID` echoes the request value, or is 0 if none was sent. `ServerTransactionID` starts at 1 and increases by one per response.
* The `Content-Type` header must be `application/json`, optionally with `charset=utf-8`.[^ascom-report]

| HTTP status | Use |
|---|---|
| 200 | The member was executed, **including ASCOM errors**, which are reported in `ErrorNumber` |
| 400 | The request was not understood: bad path, unknown device or member, missing or unusable parameter. Plain-text body. |
| 500 | Serious technical error. Plain-text body. |

The spec doesn't mention 404 or 405. ConformU accepts both for bad paths.[^ascom-report]

# Error numbers

| Number | Meaning |
|---|---|
| 0x400 | Property or method not implemented, including `command*` members and an `action` member without any actions |
| 0x401 | Invalid value |
| 0x402 | Value not set |
| 0x407 | Not connected |
| 0x408, 0x409 | Invalid while parked; invalid while slaved (not relevant to focusers) |
| 0x40B | Invalid operation |
| 0x40C | Action not implemented: an unknown name was passed to `action` |
| 0x40E | Operation cancelled |
| 0x4FF | Unspecified error (defined only in ASCOMLibrary) |
| 0x500 to 0xFFF | Driver-specific errors |

All from the report.[^ascom-report]

# What ConformU checks in the protocol

ConformU has two separate runs, `alpacaprotocol` and `conformance`. Errors and issues count as failures in both.[^ascom-report]

* **Wrong casing of a PUT member parameter**, such as `pOSITION`: expects HTTP **400**. A success is an issue.
* **Lowercase `clientid` or `clienttransactionid`:** expects 200. On PUT it expects a `ClientTransactionID` of 0 in the response, but only notes it as information if the value is echoed.
* **Nonsense parameter value:** expects 400, or 200 with an InvalidValue error.
* **Invalid `ClientID` or `ClientTransactionID`:** accepts 200 or 400 by default.
* **Timing targets:** 0.1 s for property reads and 1 s for `Move`, `Halt`, `Connect`, `Disconnect` and writes. Misses are reported separately and don't fail the run.
* **Not tested:** the discovery responder and the setup pages.

# Related

[IFocuserV4](ifocuser-v4.md), [INDI client](indi-alpaca-focuser.md), [points the spec leaves open](../open-questions/verify-alpaca-ifocuserv4-spec.md), [legacy firmware lessons](legacy-cpp-firmware.md).

[^ascom-report]: Research report on the official ASCOM Alpaca and IFocuserV4 sources (2026-12-23)
