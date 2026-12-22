# Design

Software architecture, loosely following domain-driven design: one Bounded Context page per subdomain, plus decision records.

## Bounded contexts

* [Focuser (core domain)](focuser.md) - The core domain that owns the focuser's logical position, limits, connection and motion lifecycle, backlash planning and position reset.
* [Motion](motion.md) - Supporting subdomain that executes motion plans as timed STEP/DIR pulses, configures the TMC2209 and verifies position with the AS5600 encoder.
* [Alpaca](alpaca.md) - Supporting subdomain that implements the ASCOM Alpaca HTTP device and management APIs and UDP discovery, translating protocol requests into Focuser application calls.
* [Network](network.md) - Generic subdomain providing the USB CDC-NCM link, the IP stack and the addressing modes (and later Wi-Fi).
* [Configuration & Persistence](configuration-and-persistence.md) - Generic subdomain that loads and validates the TOML configuration with profiles and persists runtime state (positions, active profile) in flash.
* [Board & Power](board-and-power.md) - Generic subdomain encapsulating the PD-Stepper V1.1 board (pin map, power mode and VBUS monitoring, buttons, LEDs, and the ESP32 boot and partition specifics).
* [Device Management](device-management.md) - Generic subdomain for firmware identity, diagnostics (log ring buffer, UART log, device info), reboot and bootloader entry, and later OTA updates.

## Decisions

* [Decision records](decisions/index.md) - Architecture decision records (ADRs), numbered.
