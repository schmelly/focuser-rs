---
type: Open Question
title: Does a software reset restore the USB PHY to USB-Serial-JTAG?
description: It is not verified whether a software reset reverts the RTC usb_conf PHY routing that esp-hal's OTG driver changes.
tags: [esp32-s3, usb, reset, recovery]
sources:
  - id: usb-report
    resource: ../../wiki-sources/research/usb-ncm.md
    title: USB CDC-NCM on ESP32-S3 fact-finding report (2026-12-13)
generated:
  by: "human:david"
  at: "2026-12-13T12:42:11Z"
status: draft
---

# Question

After esp-hal switches the PHY to USB-OTG, does `software_reset()` (with or without `force_download_boot`) bring back USB-Serial-JTAG or ROM download mode over USB, or only an EN/power reset?

# Why it matters

The routing lives in an RTC-domain register; only EN or power reset is assumed guaranteed. This decides whether a firmware "reboot to bootloader" feature can work without buttons.[^usb-report]

# How to resolve

Test on hardware: enter OTG mode, trigger software reset and the force-download-boot path, observe USB enumeration (VID 303A PID 1001); compare with ROM persist helpers used by ESP-IDF.

# Blocks

[ESP32-S3 USB](../domain/hardware/esp32-s3-usb.md).

[^usb-report]: USB report, section 4.
