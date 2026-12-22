# Log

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
