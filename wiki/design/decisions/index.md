# Decision records

ADRs follow the shape context, options, decision, consequences. No `status` means accepted; `draft` means proposed; `deprecated` plus `superseded_by` means superseded.

## Accepted

* [ADR-0001: no_std esp-hal + Embassy as firmware platform](0001-esp-hal-embassy.md) - The firmware is written in pure Rust on no_std esp-hal with the Embassy async runtime, not on esp-idf-svc (std) and not as a hybrid with the C++/Arduino stack.
* [ADR-0002: Ethernet over USB (CDC-NCM) as primary transport](0002-ethernet-over-usb.md) - The Alpaca API is served over a USB CDC-NCM network interface on the board's USB-C port, so one cable carries power and data; Wi-Fi becomes an optional later transport.
* [ADR-0003: Pin embassy-net to git and accept esp-hal unstable](0003-dependency-pinning.md) - To get CDC-NCM working, embassy-net is pinned to a git revision and esp-hal's unstable feature is enabled, each with an explicit exit condition.
* [ADR-0004: Hardware-timer-driven STEP/DIR with a first-principles trapezoidal ramp](0004-step-generation.md) - Motion uses STEP/DIR pulses to the TMC2209, timed per step by a hardware-timer interrupt, with a trapezoidal ramp derived from first principles behind a StepGenerator trait.
* [ADR-0005: Raw TOML partition for config, sequential-storage for runtime state](0005-storage-layout.md) - The configuration TOML lives in its own raw flash partition, while frequently changing state (position per profile, active profile) lives in a wear-levelled sequential-storage key-value partition.
* [ADR-0006: Explicit network addressing modes with link-local static default](0006-network-addressing-modes.md) - The USB network supports static, dhcp-server and dhcp-client modes selected explicitly in configuration, defaulting to static 169.254.42.1/16 (link-local).
* [ADR-0007: Telescope profiles in one TOML file](0007-profiles-in-one-toml.md) - All telescope-specific settings live in named profiles inside one TOML file, with an active profile switchable at runtime and a persisted position per profile.
* [ADR-0008: MIT OR Apache-2.0 with permissive-only dependencies](0008-licensing.md) - The project is dual-licensed MIT OR Apache-2.0, dependencies are restricted to compatible licenses via cargo-deny, and algorithms are written from first principles.
