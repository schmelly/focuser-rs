---
type: Hardware
title: PD-Stepper V1.1 board
description: MCU module, USB wiring, boot procedure, pin map, CH224K power negotiation, sense circuits, connectors and gotchas of the PD-Stepper V1.1 target board; pin map is unverified against the schematic.
tags: [pd-stepper, esp32-s3, ch224k, tmc2209, pinout, board]
sources:
  - id: pd-report
    resource: ../../../wiki-sources/research/pd-stepper.md
    title: PD-Stepper research report (joshr120/PD-Stepper @ 3c40073)
  - id: pd-repo
    resource: https://github.com/joshr120/PD-Stepper
    title: joshr120/PD-Stepper upstream repository
  - id: usb-report
    resource: ../../../wiki-sources/research/usb-ncm.md
    title: USB CDC-NCM on ESP32-S3 fact-finding report (2026-12-13)
  - id: setup-session
    resource: ../../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session 2026-12-13 (hardware context only)
generated:
  by: "human:david"
  at: "2026-12-13T12:42:11Z"
status: draft
---

> **WARNING: the pin map below is UNVERIFIED against the schematic.** The research could not extract text from the schematic PDF; facts come from part and note strings in the Altium schematic document (not net connectivity) and from the example firmwares, which all agree with each other. The schematic PDF and PCB were not inspected visually.[^pd-report] See [Verify pin map vs schematic](../../open-questions/verify-pin-map-vs-schematic.md).

Target board for this project is PD-Stepper V1.1 (upstream: [joshr120/PD-Stepper](https://github.com/joshr120/PD-Stepper), analysed at commit 3c40073).[^pd-repo][^setup-session] Only one hardware design exists in the repo (V1.1; gerbers dated 2024-10-11). Revision note in the schematic: "REV 1.1: TMC CLK pin connected to GND (internal oscillator); LED colour change; LED series resistor change (dimmed); MPM3612 footprint updated."[^pd-report]

# MCU, memory, USB

* Module ESP32-S3-MINI-1-N8: 8 MB quad flash, no PSRAM. Schematic note: do not use modules with octal PSRAM because of a GPIO clash on GPIO35/36/37 (the button pins).[^pd-report]
* USB-C connector (TYPE-C-31-M-12) with USB_D_N/USB_D_P wired straight to the ESP32-S3 native USB (GPIO19 D-, GPIO20 D+), no UART bridge; TVS on USB. The same connector is the PD power input.[^pd-report][^usb-report] See [ESP32-S3 USB](esp32-s3-usb.md).
* 3V3 from an MPM3612-33 buck regulator.[^pd-report]
* Example firmwares are built for 8 MB module but the shipped merged .bin images are 4 MB (4,194,304 bytes).[^pd-report]

# Boot and flashing

* Buttons BOOT (GPIO0) and RST (EN) on the schematic. Procedure: hold BOOT, press RST, release BOOT.[^pd-report] Every example sketch waits `delay(500)` before opening serial to allow the bootloader to be entered; otherwise do the manual sequence.[^pd-report]
* Flashing options: ESPConnect web tool (Web Serial) with merged .bin images from 0x0, or Arduino IDE (board "ESP32S3 Dev Module", USB CDC on Boot enabled).[^pd-report]
* If firmware reconfigures GPIO19/20 or disables USB-Serial-JTAG early, manual boot mode is needed (report's implication).[^pd-report]
* Whether BOOT/RST are present and reachable on the installed unit is open: [BOOT/RST access](../../open-questions/boot-rst-button-access.md).

# Pin map (unverified)

| Function | GPIO | Notes |
|---|---|---|
| TMC STEP | 5 | |
| TMC DIR | 6 | unused in VACTUAL mode |
| TMC EN | 21 | active LOW; examples drive HIGH at boot to disable |
| TMC UART TX (ESP to PDN_UART) | 17 | separate TX/RX on board; examples use 115200 (one ESPHome example 712000) |
| TMC UART RX | 18 | echo not expected if truly separate (verify) |
| MS1 / MS2 | 1 / 2 | set UART address at power-up (address 0 with both LOW) |
| DIAG | 16 | StallGuard output (input to MCU) |
| INDEX | 11 | |
| SPREAD (define) | 7 | conflicts with NTC, see gotchas |
| CH224K CFG1 / CFG2 / CFG3 | 38 / 48 / 47 | |
| CH224K PG | 15 | active LOW = power good |
| AS5600 SDA / SCL | 8 / 9 | I2C address 0x36; shared with Qwiic/Stemma 4-pin header |
| Buttons SW1 / SW2 / SW3 | 35 / 36 / 37 | active LOW; SW3 increase, SW1 decrease, SW2 reset/stop in examples; external pull-ups presumed |
| LED1 (blue) / LED2 | 10 / 12 | active HIGH |
| VBUS sense ADC | 4 | ADC1_CH3 |
| NTC ADC | 7 | ADC1_CH6, 10K NTC for motor temperature |
| AUX1 / AUX2 | 14 / 13 | 3-pin JST SH header |
| USB D- / D+ | 19 / 20 | native USB |
| BOOT / EN | 0 / EN | |

TMC CLK is tied to GND (internal oscillator).[^pd-report]

# CH224K PD sink

PD voltages 5/9/12/15/20 V (PD only, no QC); 45 W or better source preferred, C-to-C cable.[^pd-report] Configuration pins CFG1/CFG2/CFG3 (schematic note: "will be 20V if all high-Z"):

| Voltage | CFG1 | CFG2 | CFG3 |
|---|---|---|---|
| 5 V | 1 | (not stated) | (not stated) |
| 9 V | 0 | 0 | 0 |
| 12 V | 0 | 0 | 1 |
| 15 V | 0 | 1 | 1 |
| 20 V | 0 | 1 | 0 |

If the MCU has not driven the pins, the chip requests 20 V; the README advises resistor R18 or setting the pins quickly at boot if the motor cannot take 20 V. The Basic and Button sketches boot with 0/0/1 (12 V). One ESPHome comment gives 5 V as OFF/ON/OFF, which the report calls a copy and paste error. The schematic also has a resistor-to-GND table for unused CFG2/CFG3.[^pd-report]

Power good: PG (GPIO15) is active LOW; sketches and ESPHome invert it. TMC enable must stay disabled until PG is low. Programming from a 5 V-only host (laptop) makes PG report bad; do not run the motor then.[^pd-report]

# Sense circuits

* VBUS: 20k/2.7k divider into GPIO4, ratio 0.1189427313 (Vbus = Vpin / 0.11894; ESPHome multiplier 8.47742), 11 dB attenuation, measurable up to about 26 V (3.1 V / 0.119).[^pd-report]
* NTC: GPIO7, 10K NTC for motor temperature. No example reads it; divider resistor and beta are not determinable from firmware.[^pd-report]

# Connectors, controls

* Motor: JST PH 4-pin; two looms with different coil order supplied (swap if the motor stutters). Do not hot-plug the motor.[^pd-report]
* AUX: 3-pin JST SH, pin1 GND, pin2 AUX1 (GPIO14), pin3 AUX2 (GPIO13); README suggests UART, I2C, STEP/DIR input or end stops. Serial_Control example uses Serial1 with RX GPIO13, TX GPIO14.[^pd-report]
* Qwiic/Stemma 4-pin JST SH shares the I2C bus with the AS5600 (external pull-ups on board).[^pd-report]
* 20K trim pot sets VREF for analog current setting when UART current is not used.[^pd-report]
* LEDs: schematic has four LED symbols (LED1 to 4); the extra ones are probably power/PG indicators.[^pd-report]

# Electrical limits

* TMC2209 sense resistor 0.1 ohm, maximum about 1.92 A RMS; peak about 2.8 A ([TMC2209 page](tmc2209.md)).[^pd-report]
* README claims about 50 W motor power at 20 V. Thermal: driver cooled through the rear aluminium heat spreader with thermal pad; PLA cover may be unsuitable for high current.[^pd-report]
* Do not back-drive the motor at speed (generator effect can damage the board or USB host).[^pd-report]
* USB-powered at 5 V the board gets at most the host's budget; see [ESP32-S3 USB](esp32-s3-usb.md).[^usb-report]

# Gotchas

* **GPIO7 conflict:** `SPREAD` is defined as 7 in all sketches, but the NTC is also on 7. Only the Basic test calls `pinMode(SPREAD, OUTPUT)` and never writes it. The likely reading is that GPIO7 is the NTC ADC and the SPREAD define is a stale alias, with spreadCycle selected over UART. Unverified: check the schematic.[^pd-report]
* Enable the driver only after PG is low and after CFG pins are set.[^pd-report]
* Quirks in sketches: `pinMode(MS1)` called twice with MS2 omitted in some; AS5600 needs a diametric magnet glued to the shaft at the right height; encoder and motor direction may be inverted; web server interrupts made position control non-smooth.[^pd-report]

[^pd-report]: PD-Stepper research report, sections 1 to 5.
[^pd-repo]: https://github.com/joshr120/PD-Stepper
[^usb-report]: USB CDC-NCM report, sections 3, 4 and 8.
[^setup-session]: Setup elicitation session, Q7: the hardware is PD-Stepper V1.1.
