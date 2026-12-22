---
type: Open Question
title: Presence and reachability of BOOT and RST buttons
description: It must be confirmed that the BOOT and RST buttons exist and can be reached on the assembled PD-Stepper.
tags: [pd-stepper, buttons, recovery]
sources:
  - id: pd-report
    resource: ../../wiki-sources/research/pd-stepper.md
    title: PD-Stepper research report (joshr120/PD-Stepper @ 3c40073)
  - id: usb-report
    resource: ../../wiki-sources/research/usb-ncm.md
    title: USB CDC-NCM on ESP32-S3 fact-finding report (2026-12-13)
generated:
  by: "human:david"
  at: "2026-12-13T12:42:11Z"
status: draft
---

# Question

Are the BOOT (GPIO0) and RST (EN) buttons present on the installed PD-Stepper and reachable when it is mounted (enclosure, heat spreader)?

# Why it matters

With USB-OTG active there is no USB-Serial-JTAG and no auto-reset, so a firmware bug may require BOOT+RST to flash again.[^usb-report] The schematic labels both buttons.[^pd-report]

# How to resolve

Inspect the physical board and enclosure; if inaccessible, plan a firmware reboot-to-download path and a fallback build.

# Blocks

[PD-Stepper V1.1](../domain/hardware/pd-stepper-v1-1.md), [ESP32-S3 USB](../domain/hardware/esp32-s3-usb.md).

[^pd-report]: PD-Stepper research report, section 2.
[^usb-report]: USB report, section 4.
