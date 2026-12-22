---
type: Requirement
title: Connectivity requirements
description: How the device shall be reachable from Windows 11 and Linux hosts over Ethernet-over-USB, and which addressing modes it shall support.
tags: [network, usb, cdc-ncm, dhcp, wifi]
status: draft
generated: { by: "human:david", at: "2026-12-13T12:39:52Z" }
sources:
  - id: session-2026-12-13
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
  - id: usb-ncm
    resource: ../../wiki-sources/research/usb-ncm.md
    title: Research report on USB CDC-NCM for the ESP32-S3
---

These requirements belong to the [Network bounded context](../design/network.md). The decisions behind them are [ADR-0002](../design/decisions/0002-ethernet-over-usb.md) and [ADR-0006](../design/decisions/0006-network-addressing-modes.md). The hardware facts are on the [ESP32-S3 USB](../domain/hardware/esp32-s3-usb.md) page.

# Requirements

## REQ-NET-001: Ethernet over USB
The device shall present a USB CDC-NCM network interface on the board's USB-C port. Alpaca HTTP and discovery run over this interface.[^session-2026-12-13]

## REQ-NET-002: Supported hosts
The interface shall work with the built-in drivers of Windows 11 and Linux. Windows 10 is explicitly unsupported because it has no NCM driver.[^session-2026-12-13][^usb-ncm]

## REQ-NET-003: Addressing modes
`network.mode` shall support three values:
- `static`
- `dhcp-server`: the device takes its static address and leases one host address, advertising no gateway and no DNS.
- `dhcp-client`: for hosts such as the owner's PINS MiniPC, which runs its own DHCP server.

The mode is chosen explicitly. There is no automatic detection.[^session-2026-12-13]

## REQ-NET-004: Zero-configuration default
The default shall be `static` with the device at `169.254.42.1/16`, a link-local address. A host that configures link-local automatically (Windows APIPA, or NetworkManager link-local) can then reach the device without manual setup.[^session-2026-12-13]

## REQ-NET-005: Wi-Fi (`deferred`)
Wi-Fi as an optional second transport, including provisioning (setup AP and stored credentials), is planned but deferred.[^session-2026-12-13]

## REQ-NET-006: mDNS (`deferred`)
Announcing a host name via mDNS is deferred.[^session-2026-12-13]

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
[^usb-ncm]: Research report on USB CDC-NCM for the ESP32-S3
