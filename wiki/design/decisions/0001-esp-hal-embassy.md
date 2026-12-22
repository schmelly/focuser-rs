---
type: Decision
title: "ADR-0001: no_std esp-hal + Embassy as firmware platform"
description: The firmware is written in pure Rust on no_std esp-hal with the Embassy async runtime, not on esp-idf-svc (std) and not as a hybrid with the C++/Arduino stack.
tags: [adr, platform, esp-hal, embassy]
generated: { by: "human:david", at: "2026-12-13T12:39:52Z" }
sources:
  - id: session-2026-12-13
    resource: ../../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
  - id: usb-ncm
    resource: ../../../wiki-sources/research/usb-ncm.md
    title: Research report on USB CDC-NCM for the ESP32-S3
  - id: devcontainer
    resource: ../../../wiki-sources/research/devcontainer-toolchain.md
    title: Research report on the devcontainer and ESP32 toolchain
---

**Status:** accepted on 2026-12-13.[^session-2026-12-13]

# Context
The firmware is a rewrite from scratch that should use modern Rust patterns, typestate in particular. The primary transport is Ethernet over USB (see [ADR-0002](0002-ethernet-over-usb.md)). The ESP32-S3 is an Xtensa chip, so every Rust option needs the Espressif `esp` toolchain installed with `espup`.[^devcontainer]

# Options
1. **no_std esp-hal + Embassy.**
   - Pure Rust and async.
   - esp-hal's drivers are themselves typestate-based.
   - Builds need only `espup` and crates.io, with no C toolchain and no Python.
   - esp-hal 1.3.0 ships an `embassy_usb_ethernet` example: CDC-NCM, embassy-net, a DHCP server and HTTP on port 80.[^usb-ncm]
2. **std on esp-idf-svc.**
   - Mature Wi-Fi, HTTP, NVS and OTA.
   - It has no Rust wrapper for TinyUSB networking, so it would need bindgen and unsafe glue.
   - It needs ESP-IDF, Python and PyPI downloads, which means more firewall holes and slower builds.[^usb-ncm]
3. **Hybrid**: a Rust staticlib inside the PlatformIO/Arduino C++ shell. This contradicts the from-scratch goal.

# Decision
Option 1: no_std **esp-hal + Embassy**.[^session-2026-12-13]

# Consequences
- Domain crates stay no_std and can be tested on the host.
- Persistence (`sequential-storage` over `esp-storage`) and OTA are assembled from crates rather than inherited from ESP-IDF.
- Some needed APIs are unstable; see [ADR-0003](0003-dependency-pinning.md).

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
[^usb-ncm]: Research report on USB CDC-NCM for the ESP32-S3
[^devcontainer]: Research report on the devcontainer and ESP32 toolchain
