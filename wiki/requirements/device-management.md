---
type: Requirement
title: Device management and diagnostics requirements
description: How the device shall expose logs, device information and reboot or bootloader entry, and later firmware updates.
tags: [diagnostics, logging, reboot, ota, device-management]
status: draft
generated: { by: "human:david", at: "2026-12-22T18:18:28Z" }
sources:
  - id: session-2026-12-13
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
  - id: usb-ncm
    resource: ../../wiki-sources/research/usb-ncm.md
    title: Research report on USB CDC-NCM for the ESP32-S3
---

When the firmware uses the USB port for networking, the ESP32-S3's USB-Serial-JTAG is no longer available for flashing or logging.[^usb-ncm] These requirements restore observability and a way to reflash. They belong to the [Device Management bounded context](../design/device-management.md). All custom endpoints live under `/x/`, outside the Alpaca namespace.[^session-2026-12-13]

# Requirements

## REQ-DEV-001: In-memory log
The firmware shall keep a ring buffer of about 16 KB holding recent log lines with sequence numbers. `GET /x/log` returns its contents, and `GET /x/log?since=<seq>` returns only newer lines.[^session-2026-12-13]

## REQ-DEV-002: UART log
The firmware shall mirror log output to UART on the AUX connector: GPIO14 TX and GPIO13 RX.[^session-2026-12-13]

## REQ-DEV-003: Reboot and bootloader entry
- `PUT /x/reboot` with `mode=normal|bootloader` shall reboot the device. With `bootloader` it reboots into the ROM download mode, so the device can be flashed without pressing buttons.
- The Alpaca action `RebootToBootloader` shall do the same as `mode=bootloader`.[^session-2026-12-13]

## REQ-DEV-004: Device information
`GET /x/info` shall return:
- firmware version and build hash
- uptime
- active profile
- power mode and VBUS voltage
- power-low state and warning counters
- configuration warnings[^session-2026-12-13]

## REQ-DEV-005: Safe HTTP semantics
Only `PUT` requests may change state; `GET` requests have no side effects. There is no authentication on the point-to-point USB link. This must be revisited when Wi-Fi is added.[^session-2026-12-13]

## REQ-DEV-006: Fallback debug build
A cargo feature shall build the firmware without the USB network, keeping USB-Serial-JTAG for logging during early bring-up.[^session-2026-12-13]

## REQ-DEV-007: OTA updates (`deferred`)
Firmware updates over the network link are planned but deferred.[^session-2026-12-13]

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
[^usb-ncm]: Research report on USB CDC-NCM for the ESP32-S3
