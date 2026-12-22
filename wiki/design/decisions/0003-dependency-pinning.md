---
type: Decision
title: "ADR-0003: Pin embassy-net to git and accept esp-hal unstable"
description: To get CDC-NCM working, embassy-net is pinned to a git revision and esp-hal's unstable feature is enabled, each with an explicit exit condition.
tags: [adr, dependencies, embassy, esp-hal]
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
The research findings that force these pins:[^usb-ncm]
- esp-hal's ESP32-S3 USB-OTG device driver (`esp_hal::usb::otg`) needs the `unstable` feature. Its module path has already moved once, from `otg_fs` in 1.0–1.2.
- embassy-usb 0.7.0's NCM class targets an embassy-net newer than the latest release (0.9.1). The esp-hal 1.3.0 example therefore pins embassy-net from git.
- The edge-net crates (edge-dhcp, edge-mdns) still pin embassy-net 0.9 and conflict with that pin. embassy-net master has its own DHCPv4 server and an mDNS feature.

# Decision
- Pin embassy-net (and related embassy crates) to the git revision the esp-hal example uses, recorded in `Cargo.toml`.
- Enable esp-hal `unstable`.
- Use embassy-net's built-in DHCP server rather than edge-net.[^session-2026-12-13]

# Exit conditions
- **embassy-net pin:** replace it with a crates.io release as soon as one supports embassy-usb's NCM class.
- **esp-hal `unstable`:** drop it once the USB-OTG driver is stabilised.
- **Review:** check both whenever esp-hal releases.

# Consequences
Builds need `codeload.github.com` / GitHub access, which the devcontainer firewall allows. Upgrades require deliberate bumps of the pinned revision.

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
[^usb-ncm]: Research report on USB CDC-NCM for the ESP32-S3
