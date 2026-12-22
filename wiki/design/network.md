---
type: Bounded Context
title: "Network"
description: Generic subdomain providing the USB CDC-NCM link, the IP stack and the addressing modes (and later Wi-Fi).
tags: [bounded-context, network, usb, cdc-ncm, dhcp]
status: draft
generated: { by: "human:david", at: "2026-12-13T12:39:52Z" }
sources:
  - id: session-2026-12-13
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
---

**Subdomain type:** Generic. This page is a stub from project setup, to be elaborated in P2 (requirements and design).[^session-2026-12-13]

Network brings up embassy-usb with the NCM class and embassy-net on top. It applies the configured addressing mode and hands sockets to [Alpaca](alpaca.md).

# Ubiquitous language
- **Link**: the USB CDC-NCM interface.
- **Mode**: `static` | `dhcp-server` | `dhcp-client`.
- **Link-local default**: 169.254.42.1/16.

# Responsibilities
- USB device descriptors and the NCM class.
- embassy-net stack, DHCPv4 server or client, and UDP broadcast reception for discovery.
- Later: Wi-Fi as a second interface.

# Relationships
- Provides sockets to [Alpaca](alpaca.md).
- Reads settings from [Configuration & Persistence](configuration-and-persistence.md).

# Requirements and decisions
- [Connectivity requirements](../requirements/connectivity.md)
- [ADR-0002 Ethernet over USB](decisions/0002-ethernet-over-usb.md)
- [ADR-0003 dependency pinning](decisions/0003-dependency-pinning.md)
- [ADR-0006 addressing modes](decisions/0006-network-addressing-modes.md)

# Open design questions (P2)
- Fixed or configurable MAC addresses for the two ends of the NCM link.
- Behaviour on USB unplug or replug (the link goes down, motion continues).

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
