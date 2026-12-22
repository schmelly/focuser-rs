# Requirements

High-level requirements with `REQ-<AREA>-NNN` statements and acceptance criteria. Deferred items are tagged `deferred`. Every page is `draft` until the owner reviews it.

## Functional

* [Alpaca interface requirements](alpaca-interface.md) - What the firmware's ASCOM Alpaca API, discovery and management endpoints shall provide so that Windows ASCOM clients and INDI can drive the focuser.
* [Focuser behaviour requirements](focuser-behaviour.md) - How the focuser shall position, halt, reset, compensate backlash and persist its position on a Celestron RASA 8 or EdgeHD 8 with a directly coupled knob motor.
* [Motion and encoder requirements](motion-and-encoder.md) - How the firmware shall generate stepper motion, drive the TMC2209 and use the AS5600 encoder to verify position and detect slip.
* [Power requirements](power.md) - How the firmware shall run the PD-Stepper from a 5 V USB-C host port, protect against undervoltage and later select USB-PD voltages.
* [Connectivity requirements](connectivity.md) - How the device shall be reachable from Windows 11 and Linux hosts over Ethernet-over-USB, and which addressing modes it shall support.
* [Configuration and profile requirements](configuration.md) - How the device shall be configured through a TOML file in flash, with per-telescope profiles and device-wide settings.
* [Device management and diagnostics requirements](device-management.md) - How the device shall expose logs, device information and reboot or bootloader entry, and later firmware updates.

## Cross-cutting

* [Non-functional requirements](non-functional.md) - Cross-cutting constraints on language, architecture, testability and licensing of the focuser firmware.
