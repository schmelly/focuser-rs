# Log

## 2026-12-23

* **Decision**: Alpaca conformance (`wiki-sources/sessions/2026-12-23-alpaca-conformance.md`). Moves stop at the soft limits `0` and `MaxStep` without an error, and `max_increment` is removed. `Halt` answers once the motor has stopped. PUT parameter names must be cased exactly. v1 serves a static setup page. The device number is fixed at 0. Updated REQ-ALP-001/003/006/007/009, REQ-FOC-001/002/005, REQ-CFG-003 and the Alpaca and Focuser contexts; added REQ-FOC-009 and REQ-ALP-010. The five open questions behind these decisions are resolved and removed.
* **Ingest**: Research report on the official ASCOM sources and ConformU (`wiki-sources/research/ascom-alpaca-spec.md`). Rewrote `domain/ascom-alpaca-protocol.md` and `domain/ifocuser-v4.md`; corrected among others InvalidOperation (0x40B, not 0x402), the out-of-range `Move` and PUT parameter casing. Added the open questions `move-limits.md`, `halt-and-ismoving.md`, `put-parameter-casing.md` and `setup-page-stub.md`, with conflict notes at REQ-ALP-006, REQ-ALP-007, REQ-ALP-009 and REQ-FOC-002. Reduced `verify-alpaca-ifocuserv4-spec.md` to the points the spec leaves open.
* **Ingest**: Research report on INDI's `indi_alpaca_focuser` (`wiki-sources/research/indi-alpaca-focuser.md`). Added `domain/indi-alpaca-focuser.md` and the open question `configurable-device-number.md`. Reduced `indi-alpaca-focuser-requirements.md` to what needs hardware. Updated REQ-ALP-003, the Alpaca context, the discovery open question and the work plan.
* **Update**: P0 Setup is finished: the setup is committed, the toolchain checks in the rebuilt devcontainer pass and the OKF validator is clean. The work plan moved to P1 Knowledge ingestion, starting with the official ASCOM Alpaca/IFocuserV4 specification and `indi_alpaca_focuser`.

## 2026-12-22

* **Decision**: Undervoltage recovers automatically instead of latching a fault (`wiki-sources/sessions/2026-12-22-undervoltage-recovery.md`). REQ-PWR-002 gives proposed recovery details. The Focuser and Board & Power contexts, REQ-MOT-004 and REQ-DEV-004 were updated; the firmware no longer has latched faults.
* **Decision**: Encoder deviations (post-move error, slip while holding) are logged warnings, never faults (`wiki-sources/sessions/2026-12-22-encoder-warnings.md`). Alerting on warnings is deferred (REQ-MOT-010). Updated REQ-MOT-005/006 and the Focuser context's definition of Fault.
* **Decision**: Homing is out of scope, no longer deferred (`wiki-sources/sessions/2026-12-22-homing-out-of-scope.md`). The focuser never drives into the mirror cell's endstops; the user rough-focuses by hand. Updated REQ-FOC-007, REQ-MOT-009 and the work plan.
* **Update**: `procedures/esp32-dev-environment.md` gained a section on managing the egress firewall: the owner changes it as root (`wiki-sources/sessions/2026-12-22-firewall-access.md`), with temporary and permanent allowlisting, refreshing and inspecting. The later sections are renumbered.

## 2026-12-21

* **Decision**: Target telescopes are limited to the RASA 8 and EdgeHD 8 (`wiki-sources/sessions/2026-12-21-telescope-scope.md`). `domain/focuser-optics-and-mechanics.md` no longer covers the RASA 11, the EdgeHD 11 or standard SCTs; `open-questions/travel-per-knob-revolution.md` was updated to match.

## 2026-12-13

* **Decision**: Q32 amends the crate layout. A separate `as5600` driver crate is added. Encoder logic goes into the `motion` module of `focuser-core`. Updated `CLAUDE.md`, the Motion bounded context, the AS5600 page and the work plan.
* **Setup**: Created the OKF bundle at `wiki/`. Raw sources moved to `../wiki-sources/`. The chat export was removed from the project and from git history at the owner's request.
* **Decision**: Recorded the setup elicitation session (Q1–Q31) in `wiki-sources/sessions/2026-12-13-setup-elicitation.md`. Accepted ADRs 0001–0008: esp-hal + Embassy, Ethernet over USB, dependency pinning, step generation, storage layout, addressing modes, profiles and licensing.
* **Ingest**: Stored research sub-agent reports in `wiki-sources/research/`: rasa-focuser, pd-stepper, devcontainer-toolchain, usb-ncm and motor-optics. Wrote the domain and hardware pages and 11 open questions from them.
* **Update**: Wrote draft requirements (8 areas), seven bounded-context stubs, the ESP32 dev-environment procedure, the work plan and `CLAUDE.md`. Updated the devcontainer: toolchain, USB passthrough and firewall domains.
