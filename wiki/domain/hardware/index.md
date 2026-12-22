# Hardware

## Board and MCU

* [PD-Stepper V1.1 board](pd-stepper-v1-1.md) - MCU module, USB wiring, boot procedure, pin map, CH224K power negotiation, sense circuits, connectors and gotchas of the PD-Stepper V1.1 target board; pin map is unverified against the schematic.
* [ESP32-S3 USB (Serial-JTAG vs OTG, CDC-NCM support, power)](esp32-s3-usb.md) - Shared USB PHY consequences for flashing and logging, download-mode recovery, CDC-NCM support in esp-hal and embassy-usb with versions, host OS driver support and USB power limits.

## Driver, encoder, motor

* [TMC2209 stepper driver (as used on PD-Stepper)](tmc2209.md) - TMC2209 facts relevant to the focuser: UART addressing, sense resistor and current formula, chopper modes, standstill settings, VACTUAL, StallGuard signals and settings used by example firmwares.
* [AS5600 magnetic encoder (on PD-Stepper)](as5600.md) - AS5600 facts from the PD-Stepper board and examples: I2C address and pins, raw-angle register, 4096 counts per revolution and direction inversion.
* [Motor 17HM08-1204S](motor-17hm08-1204s.md) - Specification table of the 17HM08-1204S stepper with source and verification status, plus derived 5 V corner speed, holding torque, power and supply current.
