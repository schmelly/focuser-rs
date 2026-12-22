<!-- Raw source: decision record of the project-setup elicitation session between the project owner (human:david) and claude-code/claude-opus-5-5 on 2026-12-13. Immutable: later changes are recorded as new sessions or ADRs. -->

# Setup elicitation session, 2026-12-13

The owner answered numbered questions (Q1–Q31). Each item below is what the owner decided, after the assistant's recommendation and any amendment.

## Knowledge base and working rules

- **Q1** The OKF bundle root is `wiki/`. Raw sources move out of the bundle to `./wiki-sources/`.
- **Q2** `wiki/log.md` uses the OKF format: `## YYYY-MM-DD` headings, newest first.
- **Q3** The concept types are Requirement, Domain Concept, Hardware, Bounded Context, Decision, Plan, Open Question and Procedure.
  - There is no "Source Summary" type. Pages cite raw sources directly.
  - The owner did not object to adding Procedure.
- **Q4** ADRs live at `wiki/design/decisions/NNNN-slug.md`. OKF status maps as follows: draft = proposed, stable = accepted, deprecated + superseded_by = superseded.
- **Q5** The reviewer id is `human:david`. A verification is recorded only on the owner's explicit approval of a page.
- **Q9** The assistant never commits. The owner reviews and commits every change. The one exception was the owner-requested rewrite of the initial commit, which removed a chat export.
- **Q11** Research-agent reports are stored in `wiki-sources/research/` as derived sources, together with the upstream commit they analysed.
- **Q28** License and third-party rules:
  - The project is licensed `MIT OR Apache-2.0`.
  - Only dependencies and references compatible with that license are allowed, enforced by cargo-deny.
  - Algorithms are written from first principles.
  - No third-party stepper library is named anywhere: wiki, sources, code or commits.
  - Licenses of other projects are not discussed in the project.

## Platform

- **Q6** Platform and transport (ADR-0001..0003):
  - Use no_std esp-hal with Embassy.
  - The primary transport is Ethernet over USB (CDC-NCM), so a single USB-C cable powers the board and carries Alpaca. Wi-Fi is optional and comes later.
  - Pin embassy-net to git and use the esp-hal `unstable` feature.
- **Q7** The hardware is PD-Stepper **V1.1** with the onboard AS5600. The pin map stays unverified until it is checked against the schematic.
- **Q12** Supported hosts are Windows 11, with ASCOM Alpaca clients such as N.I.N.A. as the control application, and Linux with INDI's `indi_alpaca_focuser`. Windows 10 is out of scope because it has no NCM driver.
- **Q20** Motor drive (ADR-0004):
  - STEP/DIR outputs to the TMC2209 through a `StepGenerator` abstraction.
  - A trapezoidal ramp written from first principles and tested on the host.
  - Each step is timed by a hardware-timer interrupt, implemented as a raw high-priority handler that is never polled, with an exact step count.
  - RMT is a possible alternative behind the same trait.
- **Q22** The Cargo workspace has the crates `focuser-core` (no_std, host-tested), `alpaca-proto` (no_std, host-tested), `tmc2209` and `firmware` (esp-hal binary).
- **Q32** (amends Q22) The AS5600 gets its own driver crate, `as5600`. Both driver crates are chip access only, built on the embedded-hal(-async) traits. The encoder logic (turn tracking, count-to-step conversion, post-move check, slip detection) lives in the `motion` module of `focuser-core`, next to the `focuser` module. The hardware-timer `StepGenerator` lives in `firmware`. Existing `tmc2209`/`as5600` crates are evaluated first.

## Scope (v1)

- **Q8** What v1 covers:
  1. Alpaca IFocuserV4 passing ConformU, plus discovery and the management API. It must also work with INDI `indi_alpaca_focuser`.
  2. Absolute positioning, Halt, MaxStep and MaxIncrement. Resetting the position works as in the old firmware (see Q16).
  3. Position persists across reboots.
  4. Wi-Fi provisioning is wanted but deferred. Ethernet over USB comes first.
  5. The setup page is deferred. Initially a runtime-writable TOML file is flashed to persistent storage.
  6. Backlash compensation is in v1.
  7. The AS5600 encoder is used in v1 (see Q19).
  8. Homing via StallGuard is planned but deferred. Use a soft position reset instead, because the RASA and EdgeHD have no good mechanical endstops.
  9. Temperature compensation is out of scope. The owner refocuses periodically from N.I.N.A.
  10. OTA is planned but deferred.
  11. USB-PD voltage selection is planned but deferred. The board starts on 5 V only, in a "developer mode" in which the power-good signal is ignored.
- **Q13/Q13′/Q25** Power:
  - A 5 V mode is set in config.
  - The driver is enabled whenever the board is powered and not in a fault state, so holding torque is always applied.
  - Run current defaults to 400 mA and hold current to 100 mA, both configurable.
  - VBUS below about 4.6 V disables the driver and latches a fault.
  - In P3 the owner's USB-C tester measures what power the MiniPC port advertises and the current drawn idle, holding and moving.
  - Hold test: in P5, a long hold test at several tilt angles with the encoder watching for drift.
- **Q14/Q14′** Diagnostics:
  - UART log on the AUX connector (GPIO14 TX, GPIO13 RX).
  - A 16 KB in-memory ring log, read with `GET /x/log?since=`.
  - `PUT /x/reboot mode=normal|bootloader`, also exposed as the Alpaca action `RebootToBootloader`.
  - `GET /x/info`.
  - Only PUT requests have side effects. There is no authentication on the point-to-point link; revisit when Wi-Fi arrives.
  - A fallback build keeps USB-Serial-JTAG for logging.
- **Q15/Q15′/Q15″** Network modes are `static`, `dhcp-server` and `dhcp-client`. The default is `static` at link-local 169.254.42.1/16. The owner's PINS MiniPC, which runs its own DHCP server, uses `dhcp-client`. There is no automatic mode detection.
- **Q16** Position reset sets the position to MaxStep/2, the midpoint of the 0..MaxStep range, rounded down.
  - It is allowed only when idle; otherwise it fails with InvalidOperation.
  - It is triggered by the Alpaca action `ResetPosition` or a long press on SW1.
  - The new position is persisted immediately.
- **Q17** Storage: the config TOML sits in a raw flash partition. Position and the active profile go in a wear-levelled `sequential-storage` key-value partition, saved when motion stops and on reset.
- **Q18/Q18′/Q31** Backlash compensation:
  - It is enabled by default, using overshoot and return.
  - The final approach direction uses the community terms `inward`/`outward`, with a comment in the Celestron profiles mapping them to knob cw/ccw. Celestron advises finishing anticlockwise.
  - The motor is coupled directly to the focuser knob, with no gears.
- **Q19** Encoder: after each move the firmware checks the encoder and makes a correcting move if the error exceeds the tolerance. Repeated failure latches a fault. Continuous closed-loop control is deferred.
  - The owner noted that an unpushed newer version of the C++ firmware already implemented encoder use.
- **Slip while holding**: a fault is raised when the slip exceeds `hold_slip_tolerance_steps`. The assistant chose a default of 4 steps, about 1.9 µm at the 750 µm/rev placeholder and 4× microstepping. That is about CFZ/5 for the RASA 8 and about 10 AS5600 counts.
- **Q26/Q26′** Defaults come from the old setup:
  - Motor 17HM08-1204S (0.9°), 4× microstepping (configurable), 1 rev/s, 6400 steps/s² acceleration.
  - max_step 9600, max_increment 1600.
  - travel_per_rev_um = 750 as an unverified placeholder.
- **Q27/Q29/Q30** Profiles live in one TOML file from the start.
  - There are two profiles for now: `rasa8` and `edgehd8`. The owner has the 8" versions.
  - Settings per profile: motion, limits, backlash and encoder tolerances.
  - Device-wide settings: active_profile, network, power, logging and identity.
  - The profile is switched with the Alpaca action `SetProfile` or `PUT /x/profile`, only while idle, and takes effect live. Each profile keeps its own persisted position.

## Design

- **Q21/Q21′** There are seven bounded contexts:
  - Focuser (core)
  - Motion
  - Alpaca
  - Network
  - Configuration & Persistence
  - Board & Power
  - Device Management
- **Q23** Requirements have one page per area, with `REQ-<AREA>-NNN` "shall" statements and acceptance criteria. Deferred items are tagged `deferred`.
- **Q24** Work-plan phases:
  - P0 setup
  - P1 knowledge ingestion
  - P2 requirements and design
  - P3 walking skeleton on hardware
  - P4 core domain, host-tested
  - P5 motion and calibration
  - P6 Alpaca, ConformU and INDI
  - P7 config and persistence
  - Deferred items follow after P7.
