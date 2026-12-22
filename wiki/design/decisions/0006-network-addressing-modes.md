---
type: Decision
title: "ADR-0006: Explicit network addressing modes with link-local static default"
description: The USB network supports static, dhcp-server and dhcp-client modes selected explicitly in configuration, defaulting to static 169.254.42.1/16 (link-local).
tags: [adr, network, dhcp, link-local]
generated: { by: "human:david", at: "2026-12-13T12:39:52Z" }
sources:
  - id: session-2026-12-13
    resource: ../../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session, 2026-12-13
---

**Status:** accepted on 2026-12-13.[^session-2026-12-13]

# Context
- **PINS MiniPC:** the owner's Linux MiniPC (PINS) runs its own DHCP server and Wi-Fi access point, and can hand the focuser an address.
- **Windows 11:** it runs no DHCP server on an NCM interface. When no DHCP answers, it falls back to a link-local (APIPA) address.
- **Auto-detection:** "DHCP client first, then server" risks two DHCP servers on the link and races at boot.[^session-2026-12-13]

# Decision
`network.mode` takes one of three values:
- `static`
- `dhcp-server`: the device leases one host address and advertises no gateway or DNS.
- `dhcp-client`

The **default is `static` at `169.254.42.1/16`**. There is no automatic detection.[^session-2026-12-13]

# Consequences
- **Default:** a fresh device is reachable from Windows 11 without configuration once APIPA has kicked in, which can take up to about a minute.
- **PINS:** set `dhcp-client`.
- **Linux without PINS:** use `ipv4.method=link-local` or switch to `dhcp-server`.
- **Discovery:** Alpaca discovery relies on broadcast reception on the link; this is open until verified on hardware.

[^session-2026-12-13]: Setup elicitation session, 2026-12-13
