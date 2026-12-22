---
type: Open Question
title: MiniPC USB-C port power capability
description: The power the owner's MiniPC USB-C port advertises and delivers is unknown and is to be measured with the owner's USB-C tester.
tags: [usb, power, minipc, measurement]
sources:
  - id: usb-report
    resource: ../../wiki-sources/research/usb-ncm.md
    title: USB CDC-NCM on ESP32-S3 fact-finding report (2026-12-13)
  - id: motor-report
    resource: ../../wiki-sources/research/motor-optics.md
    title: 17HM08-1204S and Celestron focus mechanics report (2026-12-13)
  - id: setup-session
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session 2026-12-13
generated:
  by: "human:david"
  at: "2026-12-13T12:42:11Z"
status: draft
---

# Question

What does the MiniPC's USB-C port advertise (Default USB 500/900 mA, 1.5 A, 3 A, or PD) and what current does the board draw idle, holding and moving at 5 V?

# Why it matters

A plain host port gives only 5 V at 100/500 mA (Type-C 1.5 or 3 A advertised); the ESP32-S3 draws about 0.1 to 0.3 A with Wi-Fi off and the motor adds about 0.02 to 0.27 A by estimate, so the budget is tight, and plug-in inrush can brown out the bus.[^usb-report][^motor-report] The report says a MiniPC port normally advertises Default USB or 1.5 A, which is unmeasured here.[^usb-report]

# How to resolve

Measure with the owner's USB-C tester (planned for P3 in the work plan): advertised capability and current in idle, hold and move states.[^setup-session]

# Blocks

[ESP32-S3 USB](../domain/hardware/esp32-s3-usb.md), [Motor 17HM08-1204S](../domain/hardware/motor-17hm08-1204s.md).

[^usb-report]: USB report, section 8.
[^motor-report]: Motor report, derivations (d).
[^setup-session]: Setup elicitation session, Q13.
