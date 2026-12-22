---
type: Decision
title: "ADR-0002: Ethernet over USB (CDC-NCM) as primary transport"
description: The Alpaca API is served over a USB CDC-NCM network interface on the board's USB-C port, so one cable carries power and data; Wi-Fi becomes an optional later transport.
tags: [adr, network, usb, cdc-ncm]
generated: { by: "human:david", at: "2026-12-13T12:39:52Z" }
sources:
  - id: session-2026-12-13
    resource: ../../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
  - id: usb-ncm
    resource: ../../../wiki-sources/research/usb-ncm.md
    title: Research report on USB CDC-NCM for the ESP32-S3
---

**Status:** accepted on 2026-12-13.[^session-2026-12-13]

# Context
The owner wants a single USB-C cable from the MiniPC to the PD-Stepper that both powers the board and carries Alpaca. That limits the supply to 5 V, which is acceptable for this slow application.[^session-2026-12-13]
- **Stack:** embassy-usb provides `cdc_ncm`, which can turn into an embassy-net device, and `cdc_ecm`. It has no RNDIS class.[^usb-ncm]
- **Host drivers:** Windows 11, Linux and macOS have built-in NCM drivers; Windows 10 does not.[^usb-ncm]
- **Shared PHY:** on the ESP32-S3, USB-OTG and USB-Serial-JTAG share one PHY. Using OTG removes USB-Serial-JTAG for flashing and logging.[^usb-ncm]

# Decision
Use USB CDC-NCM via embassy-usb and embassy-net as the primary transport. Wi-Fi is deferred and optional.[^session-2026-12-13]

# Consequences
- Windows 10 is unsupported.
- Logging moves to UART plus an in-memory log. Reflashing goes through BOOT+RST or a software reboot into ROM download mode (see [device management requirements](../../requirements/device-management.md)).
- The NCM link can't be tested inside WSL2, because the kernel has no `cdc_ncm` module installed. Test directly on Windows 11 or Linux.[^usb-ncm]
- Addressing modes are covered by [ADR-0006](0006-network-addressing-modes.md).

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
[^usb-ncm]: Research report on USB CDC-NCM for the ESP32-S3
