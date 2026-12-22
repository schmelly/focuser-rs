---
type: Hardware
title: ESP32-S3 USB (Serial-JTAG vs OTG, CDC-NCM support, power)
description: Shared USB PHY consequences for flashing and logging, download-mode recovery, CDC-NCM support in esp-hal and embassy-usb with versions, host OS driver support and USB power limits.
tags: [esp32-s3, usb, cdc-ncm, esp-hal, embassy, usb-otg, power]
sources:
  - id: usb-report
    resource: ../../../wiki-sources/research/usb-ncm.md
    title: USB CDC-NCM on ESP32-S3 fact-finding report (2026-12-13)
  - id: pd-report
    resource: ../../../wiki-sources/research/pd-stepper.md
    title: PD-Stepper research report (joshr120/PD-Stepper @ 3c40073)
  - id: pd-repo
    resource: https://github.com/joshr120/PD-Stepper
    title: joshr120/PD-Stepper upstream repository
generated:
  by: "human:david"
  at: "2026-12-13T12:42:11Z"
status: draft
---

All statements come from the USB research report (source checkouts and raw GitHub files; crates.io, docs.rs and Microsoft docs were unreachable).[^usb-report] Board wiring: [PD-Stepper V1.1](pd-stepper-v1-1.md) (USB D-/D+ on GPIO19/20, unverified pin map).

# Shared PHY: USB-Serial-JTAG vs USB-OTG

* The S3 has one internal full-speed PHY shared by USB-Serial-JTAG and USB-OTG. esp-hal's OTG driver sets `LPWR.usb_conf` (`sw_hw_usb_phy_sel=1`, `sw_usb_phy_sel=1`) so OTG gets the PHY.[^usb-report]
* Consequence: once firmware runs the OTG device (for example CDC-NCM), USB-Serial-JTAG (the `/dev/ttyACM` path used by espflash, probe-rs and logging) disappears from the host. Logging must use UART pins; the esp-hal example uses `esp_log::init_uart!`. esp-hal has a config option `ESP_HAL_CONFIG_KEEP_USB_SERIAL_JTAG_ENABLED` (default true) to disconnect USB-Serial-JTAG at startup. No auto-reset (DTR/RTS) exists once OTG is active.[^usb-report]
* esp-hal hard-wires VBUSVALID/BVALID high (no VBUS sensing); fine for bus-powered use.[^usb-report]
* eFuses `USB_PHY_SEL`, `DIS_USB_JTAG`, `DIS_USB_SERIAL_JTAG`, `DIS_DOWNLOAD_MODE` exist; do not burn casually.[^usb-report]

# Download-mode re-entry

* Reliable: hold BOOT (GPIO0 low), tap RESET/EN or replug power; ROM download mode appears as USB-Serial-JTAG (VID 303A, PID 1001); flash with espflash.[^usb-report]
* Firmware-triggered: set `force_download_boot` (RTC_CNTL_OPTION1_REG bit 0, present in the PAC as `LPWR::regs().option1()`) and call `esp_hal::system::software_reset()`. esp-hal has no API for it. ESP-IDF additionally calls ROM `usb_dc_prepare_persist()` and `chip_usb_set_persist_flags(...)` (symbols in the ROM linker script) to persist USB state across the reset, in its ROM CDC console only; esp_tinyusb has no reboot-to-download helper.[^usb-report]
* Whether a software reset restores the USB-Serial-JTAG routing is NOT verified (an RTC-domain register); only EN/power reset is assumed guaranteed: [software reset restores USB PHY?](../../open-questions/software-reset-usb-phy.md). Reachability of BOOT/RST: [BOOT/RST access](../../open-questions/boot-rst-button-access.md).[^usb-report]

# CDC-NCM support status

| Component | Status (as of 2026-12-13) |
|---|---|
| esp-hal | latest release `esp-hal-v1.3.0` (2026-12-07); S3 OTG device driver in `esp_hal::usb::otg` (`Usb::new_fs(USB_FS, dp GPIO20, dm GPIO19)`, `embassy_usb_device::{Driver, Config}`), behind the `unstable` feature; esp-metadata marks S3 `usb_otg` support "partial" (issue #6785; USB-Serial-JTAG also partial, #6787). The module path has moved at least twice (`otg_fs` earlier). Driver implements embassy-usb-driver 0.3 for embassy-usb 0.7. |
| esp-hal example | `examples/async/embassy_usb_ethernet`: CDC-NCM + embassy-net + DHCP server + small HTTP server on port 80; device IP 10.42.0.1/24, pool .100 to .199; DP GPIO20, DM GPIO19. |
| embassy-usb | 0.7.0 (2026-12-07) has `cdc_ncm` (with `embassy_net` submodule) and new `cdc_ecm`; no RNDIS class. NCM limits: NTB max 2048, one datagram per NTB. |
| embassy-net | latest published tag `embassy-net-v0.9.1` is smoltcp-based, but NCM in embassy-usb 0.7.0 needs the unreleased xarxa-based embassy-net from git. The esp-hal example pins `[patch.crates-io] embassy-net = { git = ".../embassy", rev = "5b9fb268e6ca989ca1698063a970134f4b7a9a4c" }` (plus embassy-sync/time/time-driver), which is the `embassy-usb-v0.7.0` tag commit. |
| embassy-net git features | built-in DHCPv4 server (`dhcpv4-server`, static IPv4 required), `mdns`, `multicast`. |
| edge-net | edge-dhcp 0.8.1 / edge-mdns 0.9.0 target embassy-net 0.9, incompatible with the git version; use the built-in DHCP server instead. |

[^usb-report] Hardware notes from esp-hal metadata: FIFO 256 words, 5 TX FIFOs; NCM needs EP0, notification IN, bulk IN and bulk OUT; an NCM plus CDC-ACM composite needs about 5 IN endpoints, probably OK but not verified. Throughput is full-speed 12 Mbit/s only. No third-party example projects were found; the esp-hal example is the only reference.[^usb-report] Alpaca discovery over this link is untested: [discovery over NCM](../../open-questions/alpaca-discovery-over-ncm.md).

# Host OS support

| Host | NCM support |
|---|---|
| Windows 11 | built-in driver, no MS OS descriptors needed (exact build numbers unverified; 21H2/22000+ recalled, not sourced) |
| Windows 10 | not supported (a driver may exist to install) |
| Linux | `cdc_ncm` and `cdc_ether` in mainline |
| macOS | native NCM and ECM; embassy has an Apple workaround |
| Android | spotty (host MAC with the locally-administered bit set breaks it) |
| WSL2 | kernel config has `CONFIG_USB_NET_CDC_NCM=m` but no modules on disk (no `cdc_ncm.ko`), so it cannot load them without a modules VHD or custom kernel |

Windows has no native ECM driver; RNDIS (Windows legacy) is not available in embassy-usb. For testing, run the device on the Windows 11 host or a Linux box. usbipd/WSL additionally drops zero-length OUT packets (ZLP caveat, from the esp-hal qa_usb docs).[^usb-report]

# USB power limits

* USB 2.0: 100 mA unconfigured, up to 500 mA (bMaxPower <= 500 mA) at 5 V after configuration; USB 3.x host 900 mA.[^usb-report]
* USB Type-C without PD: Rp advertises Default USB (500/900 mA), 1.5 A or 3 A at 5 V; a MiniPC port normally advertises Default USB or 1.5 A (report's statement). The actual port is to be measured: [MiniPC USB-C power](../../open-questions/minipc-usb-c-power.md).[^usb-report]
* At 5 V the board's PD sink gives only 5 V; Power Good tells the MCU the requested voltage is absent and the stepper driver must not be enabled (README).[^pd-repo] ESP32-S3 draws about 0.1 to 0.3 A with Wi-Fi off, leaving little for a motor; plug-in inrush can brown out the bus. `embassy_usb::Config::max_power` should match true need and `self_powered=false`.[^usb-report][^pd-report] Motor current estimates: [motor page](motor-17hm08-1204s.md).

[^usb-report]: USB CDC-NCM report, sections 1, 2, 4, 6, 8.
[^pd-report]: PD-Stepper research report, sections 2 and 4.
[^pd-repo]: https://github.com/joshr120/PD-Stepper (README lines 98 and 109 per the USB report).
