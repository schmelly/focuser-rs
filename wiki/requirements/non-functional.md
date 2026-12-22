---
type: Requirement
title: Non-functional requirements
description: Cross-cutting constraints on language, architecture, testability and licensing of the focuser firmware.
tags: [non-functional, rust, licensing, testing, architecture]
status: draft
generated: { by: "human:david", at: "2026-12-13T12:39:52Z" }
sources:
  - id: session-2026-12-13
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
---

These constraints apply to every bounded context.

# Requirements

## REQ-NFR-001: Rust, written from scratch
The firmware shall be written from scratch in Rust on no_std esp-hal + Embassy. The owner's earlier C++ firmware is a domain reference, not a template.[^session-2026-12-13]

## REQ-NFR-002: Modern Rust modelling
Domain state shall be modelled with Rust types: typestate for connection and motion state, newtypes for steps and microns, and exhaustive enums for errors. Illegal states should not be representable.[^session-2026-12-13]

## REQ-NFR-003: Host testability
The focuser domain logic and the Alpaca protocol parsing and serialization shall live in no_std crates with no hardware dependency, tested with `cargo test` on the host.[^session-2026-12-13]

## REQ-NFR-004: Licensing
The project shall be licensed `MIT OR Apache-2.0`. Dependencies are restricted to compatible licenses by a `cargo-deny` allowlist, and algorithms are written from first principles.[^session-2026-12-13]

## REQ-NFR-005: Hardware target
The firmware shall run on PD-Stepper V1.1: ESP32-S3-MINI-1-N8, 8 MB flash, no PSRAM. Memory budgets must fit internal SRAM.[^session-2026-12-13]

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
