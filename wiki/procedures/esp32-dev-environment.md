---
type: Procedure
title: ESP32-S3 development and flashing from the devcontainer
description: How to rebuild the devcontainer with the Rust/Xtensa toolchain, manage its egress firewall, pass the PD-Stepper's USB through Windows and WSL2 into the container, and flash or monitor the board.
tags: [procedure, devcontainer, firewall, wsl2, usbipd, espflash, toolchain]
status: draft
generated: { by: "human:david", at: "2026-12-22T17:44:10Z" }
sources:
  - id: devcontainer
    resource: ../../wiki-sources/research/devcontainer-toolchain.md
    title: Research report on the devcontainer and ESP32 toolchain
  - id: usb-ncm
    resource: ../../wiki-sources/research/usb-ncm.md
    title: Research report on USB CDC-NCM for the ESP32-S3
  - id: firewall-session
    resource: ../../wiki-sources/sessions/2026-12-22-firewall-access.md
    title: Firewall access, 2026-12-22
---

The devcontainer runs inside WSL2 on Windows, behind an egress firewall. Toolchains are installed when the **image is built**, while the firewall is not yet active. At runtime the firewall only lets through an allowlist: GitHub, crates.io, the Rust distribution servers, Espressif downloads, docs.rs, docs.esp-rs.org and ascom-standards.org, plus the Claude Code and VS Code services.[^devcontainer] The owner can change the firewall at any time by connecting to the container as root (section 2).[^firewall-session]

# 1. Rebuild the container
1. In VS Code, run **Dev Containers: Rebuild Container**. The image then contains:
   - rustup with stable (rustfmt, clippy, rust-src)
   - cargo-binstall, espup, espflash, esp-generate, probe-rs and cargo-deny
   - the `esp` Xtensa toolchain for the ESP32-S3 (`~/export-esp.sh` is sourced by the shells)
   - `python3-yaml` for the OKF validator
   - libudev and libusb, and `usbutils`
   - the `node` user in the `dialout` group
2. Check it inside the container:
   - `rustup toolchain list` shows `stable` and `esp`.
   - `espflash --version` works.
   - `id` includes `dialout`.
   - `python3 -c "import yaml"` works.
3. If a download fails at runtime with "connection refused", see section 2.

# 2. Manage the egress firewall
The firewall is `.devcontainer/init-firewall.sh`. It runs at every container start (`postStartCommand`). It flushes all rules, then fills the ipset `allowed-domains` with GitHub's published IP ranges and the resolved addresses of a domain list. All other outbound traffic is rejected.[^devcontainer]

**Who changes it.** The `node` user (and therefore Claude) may only re-run the script unchanged with `sudo /usr/local/bin/init-firewall.sh`. Every other change is made by the owner as root.[^firewall-session] When Claude hits a blocked domain, it names the domain and asks the owner instead of working around it.

**Open a root shell** from WSL or Windows; the container name comes from `runArgs` in `devcontainer.json`:

```sh
docker exec -u root -it devcontainer-focuser bash
```

**Allow a domain temporarily** (until the next container start or firewall re-run):

```sh
d=example.org
for i in 1 2 3 4 5; do dig +short A "$d"; done | grep -E '^[0-9.]+$' | sort -u |
  while read -r ip; do ipset add -exist allowed-domains "$ip"; done
```

Resolving several times catches more of the rotating addresses of CDN-hosted domains.[^devcontainer] Undo with `ipset del allowed-domains <ip>`.

**Allow a domain permanently:**
1. Add it to the `for domain in` list in `.devcontainer/init-firewall.sh`. The file is in the repository, so the change goes through the owner's review and commit.
2. Apply it without a rebuild, as root: `bash /workspace/.devcontainer/init-firewall.sh`. The copy in `/usr/local/bin` is baked into the image, so it only picks up the change at the next rebuild.

**Refresh after "connection refused" on an allowed domain.** CDN-hosted domains (crates.io, static.rust-lang.org, docs.rs) rotate their addresses, so the resolved set goes stale. Re-run the script as `node` with `sudo /usr/local/bin/init-firewall.sh`, or as root with the workspace copy above.[^devcontainer]

**Inspect:**
- `ipset list allowed-domains` (as root) shows the allowed addresses.
- `curl -sS -o /dev/null -m 6 -w '%{http_code}\n' https://<domain>` tests reachability; `000` means blocked.

# 3. One-time Windows setup (usbipd-win)
1. In an admin PowerShell: `winget install usbipd`.
2. Plug in the PD-Stepper with a USB-C data cable. `usbipd list` shows it as **303a:1001**, "USB JTAG/serial debug unit". Note its BUSID, for example `4-2`.
3. Bind it once, which persists across reboots: `usbipd bind --busid 4-2`.[^devcontainer]

# 4. Attach the board to WSL2 for each session
1. `usbipd attach --wsl --busid 4-2 --auto-attach`. Leave it running. `--auto-attach` re-attaches whenever the ESP32-S3 re-enumerates, which happens on every reset and every flash.[^devcontainer]
2. In WSL or the container, run `lsusb` and `ls /dev/ttyACM*`. The S3's native USB appears as `/dev/ttyACM0` (CDC-ACM, major 166).
3. The container sees the board because `devcontainer.json`:
   - bind-mounts the host `/dev`, so nodes appear live after a re-attach
   - grants device cgroup rules for majors 166 (ttyACM), 188 (ttyUSB) and 189 (raw USB)

   No `--privileged` is needed.[^devcontainer]
4. If you use Docker Desktop rather than Docker Engine inside your WSL distro, attach to the distro that runs the engine.
5. If the `/dev` bind mount causes terminal problems, use the fallback: flash from Windows (`espflash.exe` on the COM port) and only build in the container.

# 5. Flash and monitor
- **Normal firmware**, using USB-NCM:
  1. The USB port is used for networking, so USB-Serial-JTAG is gone. Enter ROM download mode by **holding BOOT, tapping RST, then releasing BOOT**. Alternatively, once the firmware supports it, send `PUT /x/reboot mode=bootloader`.
  2. Run `cargo run --release`. The runner is `espflash flash --monitor`.
  3. After flashing, press RST. The board re-enumerates as a network device.[^usb-ncm]
- **Logs:** read them on the AUX UART (GPIO14 TX, GPIO13 RX) with a 3.3 V USB-serial adapter. That adapter has to be attached with usbipd as well and shows up as `/dev/ttyUSB*` or `/dev/ttyACM*`. Alternatively, read `GET /x/log`.
- **Fallback debug build** (cargo feature, no USB-NCM): USB-Serial-JTAG stays active, so `espflash flash --monitor` works over the single cable.
- **Configuration TOML:** `espflash write-bin <config-partition-offset> config.toml`. The offset comes from the project's partition table.

# 6. Testing the network link
WSL2's kernel ships `cdc_ncm` only as a module that isn't installed. The USB-NCM link therefore **cannot be used inside WSL2 or the container**.[^usb-ncm]
- **On Windows 11:** detach the board from WSL first (`usbipd detach --busid 4-2`). Windows then binds its built-in NCM driver. ConformU and N.I.N.A. run on Windows.
- **On Linux (PINS MiniPC):** the board appears as a `usb0`/`enx…` interface. Set NetworkManager to `link-local`, or to `shared`/DHCP when the device runs in `dhcp-client` mode.
- **usbipd caveat:** usbipd is known to drop zero-length USB packets, so don't judge NCM behaviour over a usbipd attach.[^usb-ncm]

[^devcontainer]: Research report on the devcontainer and ESP32 toolchain
[^usb-ncm]: Research report on USB CDC-NCM for the ESP32-S3
[^firewall-session]: Firewall access, 2026-12-22
