# CLAUDE.md — PD-Stepper Alpaca Focuser (Rust)

## Project brief

Firmware written from scratch in Rust for an **ASCOM Alpaca focuser**. It runs on the **PD-Stepper V1.1** board: ESP32-S3-MINI-1-N8, a TMC2209 stepper driver, an AS5600 magnetic encoder and a CH224K USB-PD sink. The motor is a 17HM08-1204S coupled directly to the focus knob of a Celestron RASA 8 or EdgeHD 8.

Key traits:

- **One USB-C cable** from the host MiniPC both powers the board (5 V mode at first) and carries the Alpaca API, using **Ethernet over USB (CDC-NCM)**. Wi-Fi comes later.
- **Clients:** ASCOM Alpaca clients on Windows 11, such as N.I.N.A., and INDI `indi_alpaca_focuser` on Linux. The firmware must pass ConformU.
- **Stack:** `no_std` **esp-hal + Embassy**. Domain logic is modelled with Rust types (typestate for connection and motion state) and lives in host-testable crates.
- **Reference only:** the owner's earlier C++ firmware (`schmelly/rasa_focuser`) is used for domain knowledge only. It is **not** ported 1:1.

## How to read the wiki

`wiki/` is an **OKF v0.3 bundle** (Open Knowledge Format), maintained with the LLM-wiki pattern (`wiki-sources/llm-wiki.md`, `wiki-sources/okf.md`).

1. Start with `wiki/index.md` (catalog) and `wiki/work-plan.md` (current goal and status).
2. Then go to the area you need:
    - `wiki/requirements/`: what the firmware shall do. `REQ-<AREA>-NNN` statements with acceptance criteria; deferred items are tagged `deferred`.
    - `wiki/domain/`: facts about the problem domain and hardware, such as ASCOM Alpaca, focuser optics and mechanics, and the board. Facts only, no design.
    - `wiki/design/`: one **Bounded Context** page per subdomain, plus `design/decisions/` (ADRs).
    - `wiki/open-questions/`: open facts and decisions.
    - `wiki/procedures/`: how-tos, such as the dev environment and flashing.
    - `wiki/log.md`: change log, newest first.
3. `wiki-sources/` holds **raw sources**. They are immutable and outside the bundle:
    - the pattern documents
    - `research/`: sub-agent reports, each naming the upstream commit it analysed
    - `sessions/`: decision records of elicitation sessions with the owner

## Wiki conventions (enforced)

- **One concept per file.** File names are lowercase-kebab. `index.md` and `log.md` are reserved at every level.
- **Frontmatter:** `type` is required and must come from this set only:
    - `Requirement`
    - `Domain Concept`
    - `Hardware`
    - `Bounded Context`
    - `Decision`
    - `Plan`
    - `Open Question`
    - `Procedure`
- **Other fields:** also set `title`, a one-sentence `description`, `tags` (a YAML list), and `generated: { by: "human:david", at: "<RFC3339 UTC>" }`.
- **Provenance:** list every source under `sources` (`id`, `resource`, `title`) and cite claims with footnotes whose label equals the source `id`. Write only what a source supports.
    - A raw source is cited by its file-relative path, for example `../../wiki-sources/research/pd-stepper.md`.
    - An owner decision is cited by its session record in `wiki-sources/sessions/`.
- **Status:**
    - New or unreviewed content: `status: draft`.
    - Accepted ADRs: no `status`, which means stable.
    - Superseded ADRs: `status: deprecated` plus `superseded_by`.
- **Verification:** never add a `verified` entry yourself. Only when the owner explicitly approves a page, add `verified: [{ by: "human:david", at: "<now>" }]`.
- **Links:** standard Markdown links, relative to the file. Never `[[wikilinks]]`.
- **Indexes:** each directory has an `index.md` with entries `* [Title](path) - description`. Only the root index has frontmatter.
- **Log:** `wiki/log.md` has no frontmatter. Entries go under `## YYYY-MM-DD` headings, newest first, as bullets like `* **Ingest**: …` / `* **Decision**: …` / `* **Update**: …` / `* **Lint**: …`.
- **Operations** (llm-wiki):
    - **Ingest:** a new source updates every affected page, the indexes and the log.
    - **Query:** answers worth keeping are filed back as pages.
    - **Lint:** run the validator, then check by hand for contradictions, orphans and stale claims.
- **Tooling:**
    - Validate: `python3 .claude/skills/okf-generate/scripts/validate.py wiki`
    - Scan: `python3 .claude/skills/okf-consume/scripts/scan.py wiki --unverified`
    - Use the `okf-generate` and `okf-consume` skills.
    - The tools need PyYAML, which the devcontainer installs as `python3-yaml`.

## How to work in this project

- **Never `git commit`, never push.** The owner reviews and commits every change. Leaving changes staged or unstaged is fine.
- **Work-plan first:** read `wiki/work-plan.md` and work on its current main goal. When a major step finishes, rewrite the work plan to reflect the new state; git keeps the history. Log notable changes in `wiki/log.md`.
- **Decisions:** the owner makes design decisions. Propose them as ADRs (`status: draft`) or Open Questions, and mark them accepted only after the owner agrees.
- **Research:** analyse external projects with research sub-agents on Sonnet, store their reports in `wiki-sources/research/`, then ingest them.
- **Licensing:**
    - The project is **`MIT OR Apache-2.0`**.
    - Use only dependencies and reference material compatible with that license; `cargo-deny` enforces an allowlist.
    - Write algorithms (ramp, motion, protocol) from first principles.
- **Code layout** (planned Cargo workspace):
    - `focuser-core`: no_std domain logic, host-tested.
        - `focuser`: typestate, motion plans, backlash, reset.
        - `motion`: ramp maths and encoder logic (turn tracking, count-to-step conversion, post-move check, slip detection).
    - `alpaca-proto`: no_std parsing and serialization, host-tested.
    - `tmc2209`: TMC2209 driver; chip access only.
    - `as5600`: AS5600 driver; chip access only.
    - `firmware`: esp-hal/Embassy binary, board wiring and the hardware-timer `StepGenerator`.
    - The driver crates depend only on the embedded-hal(-async) traits, so they can be tested on the host with mocked buses. Domain logic never goes into a driver crate. Existing crates are evaluated (license, async, quality) before we write our own. `motion` may later be split out of `focuser-core` without breaking anything.
    - Host tests run with `cargo test` on stable. Firmware builds use the `esp` toolchain from `espup`.
- **Environment:** the devcontainer runs on WSL2 behind an egress firewall (`.devcontainer/init-firewall.sh`). If a needed domain is blocked, tell the owner instead of working around it. To flash, follow `wiki/procedures/esp32-dev-environment.md`.
