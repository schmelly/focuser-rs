---
type: Open Question
title: Alpaca discovery broadcast reception over the NCM link with embassy-net
description: Receiving Alpaca UDP discovery broadcasts on a point-to-point USB-NCM link with embassy-net is untested.
tags: [alpaca, discovery, ncm, embassy-net]
sources:
  - id: usb-report
    resource: ../../wiki-sources/research/usb-ncm.md
    title: USB CDC-NCM on ESP32-S3 fact-finding report (2026-12-13)
  - id: indi-report
    resource: ../../wiki-sources/research/indi-alpaca-focuser.md
    title: Research report on the INDI indi_alpaca_focuser client (2026-12-23)
generated:
  by: "human:david"
  at: "2026-12-23T18:26:45Z"
status: draft
---

# Question

Does an embassy-net UDP socket on the NCM interface receive broadcast `alpacadiscovery1` datagrams sent by Windows 11 and Linux clients, and do hosts send discovery on the new adapter?

# Why it matters

Discovery is how Alpaca clients find the device. The report notes embassy-net's UdpSocket without local address receives unicast, multicast and broadcast, and that broadcast stays on the point-to-point link, but calls it a risk needing a Windows test; Windows firewall profile for new adapters is a further unknown.[^usb-report]

# How to resolve

Test on hardware with N.I.N.A. on Windows 11 and with an Alpaca discovery client on Linux (and a packet capture). `indi_alpaca_focuser` cannot serve as that client, because it does not use discovery.[^indi-report]

# Blocks

[ASCOM Alpaca protocol](../domain/ascom-alpaca-protocol.md), [ESP32-S3 USB](../domain/hardware/esp32-s3-usb.md).

[^usb-report]: USB report, section 5 and Verdict.
[^indi-report]: Research report on the INDI indi_alpaca_focuser client (2026-12-23)
