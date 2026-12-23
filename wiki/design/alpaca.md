---
type: Bounded Context
title: "Alpaca"
description: Supporting subdomain that implements the ASCOM Alpaca HTTP device and management APIs and UDP discovery, translating protocol requests into Focuser application calls.
tags: [bounded-context, alpaca, ascom, http, discovery]
status: draft
generated: { by: "human:david", at: "2026-12-23T18:42:54Z" }
sources:
  - id: session-2026-12-13
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
  - id: indi-report
    resource: ../../wiki-sources/research/indi-alpaca-focuser.md
    title: Research report on the INDI indi_alpaca_focuser client (2026-12-23)
  - id: conformance-session
    resource: ../../wiki-sources/sessions/2026-12-23-alpaca-conformance.md
    title: Alpaca conformance decisions, 2026-12-23
---

**Subdomain type:** Supporting (interface / anti-corruption layer). This page is a stub from project setup, to be elaborated in P2 (requirements and design).[^session-2026-12-13]

Alpaca shields the domain from protocol details. It parses requests, which have transaction IDs and parameter names that are case-insensitive on GET but exact on PUT[^conformance-session], calls the Focuser application service, and serialises the responses and Alpaca errors. Parsing and serialisation live in the no_std `alpaca-proto` crate, tested on the host. The HTTP server and the discovery socket live in `firmware`.

# Ubiquitous language
- **Device member**: an IFocuserV4 or common property or method.
- **ClientTransactionID / ServerTransactionID**.
- **Alpaca error**: error number plus message (NotConnected, InvalidValue, InvalidOperation, NotImplemented, ...).
- **Action**: a custom device action (`ResetPosition`, `SetProfile`, `RebootToBootloader`).
- **Discovery**: UDP 32227 request/response.

# Responsibilities
- Routing `/api/v1/focuser/0/{member}` and `/management/...`.
- Typed parameter parsing and validation; mapping errors to Alpaca error numbers.
- Discovery responder.
- Static setup page.[^conformance-session]
- Holding back the `Halt` response until the motor has stopped, without blocking other connections.[^conformance-session]
- Hosting the `/x/` endpoints on the same HTTP server, implemented by [Device Management](device-management.md).

# Relationships
- Calls [Focuser](focuser.md).
- Runs on top of [Network](network.md).

# Requirements and decisions
- [Alpaca interface requirements](../requirements/alpaca-interface.md)
- [ADR-0001 platform](decisions/0001-esp-hal-embassy.md)

# Open design questions (P2)
- HTTP server: picoserve versus a minimal server of our own on embassy-net.
- Concurrency: how many simultaneous connections, given that N.I.N.A. and INDI may poll in parallel. INDI alone needs two, because it keeps an [idle extra connection](../domain/indi-alpaca-focuser.md) open.[^indi-report]
- JSON: serde-json-core versus hand-written serialisation.

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
[^indi-report]: Research report on the INDI indi_alpaca_focuser client (2026-12-23)
[^conformance-session]: Alpaca conformance decisions, 2026-12-23
