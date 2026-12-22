---
type: Bounded Context
title: "Device Management"
description: Generic subdomain for firmware identity, diagnostics (log ring buffer, UART log, device info), reboot and bootloader entry, and later OTA updates.
tags: [bounded-context, device-management, diagnostics, logging, ota]
status: draft
generated: { by: "human:david", at: "2026-12-13T12:39:52Z" }
sources:
  - id: session-2026-12-13
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
---

**Subdomain type:** Generic. This page is a stub from project setup, to be elaborated in P2 (requirements and design).[^session-2026-12-13]

Device Management makes the device observable and maintainable now that USB-Serial-JTAG is no longer available. It covers the in-memory log, the `/x/` endpoints, rebooting into ROM download mode and, later, OTA.

# Ubiquitous language
- **Log ring**: about 16 KB of sequenced log lines.
- **Reboot mode**: `normal` | `bootloader`.
- **Device info**: version, build hash, uptime, profile, power, faults, warnings.

# Responsibilities
- Logger that writes to the ring buffer and to UART.
- `/x/log`, `/x/info`, `/x/reboot` and `/x/profile` handlers, served by Alpaca's HTTP server.
- Forced download boot via the RTC option and a software reset.
- Later: OTA.

# Relationships
- Its endpoints are hosted by [Alpaca](alpaca.md).
- Reads state from every other context.

# Requirements and decisions
- [Device management requirements](../requirements/device-management.md)
- [ADR-0002 Ethernet over USB](decisions/0002-ethernet-over-usb.md)

# Open design questions (P2)
- Whether a software reset restores the USB PHY to USB-Serial-JTAG (an open fact).
- Build hash injection: a build script embedding the git describe output.

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
