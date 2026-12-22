<!-- Raw research source. Produced 2026-12-13 by a research sub-agent (claude-code/claude-sonnet-5-5) for this project. Analysed: /workspace/.devcontainer (state of 2026-12-13) and agent knowledge. Immutable: do not edit; supersede with a new dated report. -->

# Devcontainer facts + proposals (ESP32-S3 Rust, WSL2)

## 1. Current state (observed)
- Container: Debian 13 trixie, x86_64, kernel 6.18.33.2-microsoft-standard-WSL2, user `node` (uid 1000), groups: node only (NOT dialout; group dialout exists, gid 20).
- Present: gcc, git, python3, curl, sudo, node. ABSENT: rustc, cargo, rustup, espup, espflash, probe-rs, pip/pip3, lsusb (usbutils), libudev/libusb dev pkgs.
- No /dev/ttyUSB* or /dev/ttyACM*; no /dev/bus/usb.
- sudo: `node` may only run `/usr/local/bin/init-firewall.sh` NOPASSWD; `sudo iptables`/`ipset` need a password, so not inspectable live. Allowlist read from script.
- devcontainer.json: runArgs only --name, NET_ADMIN, NET_RAW. No --device/privileged/USB mounts. postStartCommand runs the firewall script. Extensions: claude-code, eslint, prettier, gitlens (no rust-analyzer).
- Dockerfile: FROM node:lts; installs iptables/ipset/dig/jq/aggregate, git-delta, zsh-in-docker, claude-code. Runs as node.

### Firewall mechanism (init-firewall.sh)
Default-DROP OUTPUT/INPUT; allows DNS(udp53), ssh(22), lo, host /24 network, ESTABLISHED, and ipset `allowed-domains` (hash:net). Set is filled with (a) GitHub CIDRs from api.github.com/meta (web+api+git), (b) a hard-coded `for domain in ...` list, each resolved ONCE with `dig A` into /32s (fails hard if a domain does not resolve). Currently listed: registry.npmjs.org api.anthropic.com sentry.io statsig.com marketplace.visualstudio.com vscode.blob.core.windows.net update.code.visualstudio.com. To add a domain: append to that list, rebuild or re-run `sudo /usr/local/bin/init-firewall.sh` (script is baked into the image via COPY, so editing the file needs rebuild; or mount it). Pitfall: CDN-fronted hosts (static.rust-lang.org = CloudFront, static.crates.io/index.crates.io = Fastly/CloudFront, objects/release-assets.githubusercontent.com) return rotating IPs; a single dig can miss the IPs the client later gets -> intermittent "connection refused (icmp-admin-prohibited)". Mitigate by resolving several times, and/or doing all installs at image build time (firewall not active then).

### Reachability test (curl -m 6, HTTP code)
github.com 200 | github.com/esp-rs 200 | raw.githubusercontent.com 301 | objects.githubusercontent.com 404 (reachable, 404 is normal for bare host) | release-assets.githubusercontent.com 404 (reachable) |
BLOCKED (000): static.rust-lang.org, crates.io, index.crates.io, static.crates.io, docs.rs, dl.espressif.com, ascom-standards.org, pypi.org, files.pythonhosted.org.
(The two githubusercontent hosts work only because their IPs happen to fall inside GitHub meta ranges; not guaranteed - add explicitly.)

## 2. What the ESP32-S3 Rust toolchain needs
- ESP32-S3 is Xtensa. Upstream rustc has no Xtensa target -> need the Espressif Rust fork ("esp" toolchain) even for no_std esp-hal. (Only RISC-V chips C3/C6/H2 use stock rustup.) So: `espup install` is required.
- Pieces:
  - rustup (sh.rustup.rs -> static.rust-lang.org; also `rustup.rs`). Need stable first; espup then installs toolchain `esp` + `xtensa-esp32s3-elf` GCC linker + (optional) LLVM-xtensa into ~/.rustup/toolchains/esp and ~/.espup, writes ~/export-esp.sh (source it; or use rust-toolchain.toml `channel = "esp"`). For no_std esp-hal, `espup install --targets esp32s3 --std` not required; default (no_std) suffices. Add `-n`? no. Use `--export-file ~/export-esp.sh`.
  - espup: prebuilt binary from github.com/esp-rs/espup releases (objects/release-assets.githubusercontent.com) or `cargo install espup`/`cargo binstall`. It queries api.github.com (rust-esp releases: esp-rs/rust-build) and downloads rust-src + compiler tarballs from github releases; Xtensa GCC from github.com/espressif/crosstool-NG releases. dl.espressif.com is used by some esp-idf/espup tool metadata and ESP-IDF tool downloads (esp-idf std only; harmless to allow).
  - espflash (flash + serial monitor; `cargo install espflash` or prebuilt release from github.com/esp-rs/espflash). cargo-espflash also exists. Runner: `.cargo/config.toml` `runner = "espflash flash --monitor"`.
  - probe-rs (optional; ESP32-S3 USB-Serial-JTAG debug/flash/defmt-rtt via VID 303a PID 1001). Install script from github.com/probe-rs/probe-rs releases or `cargo install probe-rs-tools --locked`. Needs libusb-1.0-0-dev, libudev-dev, pkg-config, and raw USB (/dev/bus/usb) access + udev rule. For simple dev, espflash over /dev/ttyACM0 is enough; probe-rs is optional.
  - esp-generate (`cargo install esp-generate --locked`): interactive project template (esp-hal, chooses chip, defmt/log, probe-rs, embassy, etc.). Replaces cargo-generate esp-template. cargo-generate itself (optional) pulls templates from github.
  - Also useful: `cargo binstall` (github + crates.io), `ldproxy` only for std/esp-idf, `cargo install` of anything needs crates.io index.
  - esp-idf (std) path additionally needs: cmake ninja-build python3-venv python3-pip git libusb-1.0-0 clang, and domains pypi.org, files.pythonhosted.org, dl.espressif.com, github.com (submodules). NOT needed for no_std esp-hal.
- Domains to allowlist:
  - Core rust/cargo: static.rust-lang.org, index.crates.io, static.crates.io, crates.io, sh.rustup.rs (alias of rustup.rs), docs.rs (docs only), rustup.rs.
  - GitHub extras: api.github.com (already via meta), github.com (meta), objects.githubusercontent.com, release-assets.githubusercontent.com, raw.githubusercontent.com, codeload.github.com (cargo git deps / tarballs).
  - Espressif: dl.espressif.com (optional/esp-idf), docs.espressif.com, docs.esp-rs.org (docs; optional), components.espressif.com (only esp-idf std).
  - Python (only esp-idf/esptool via pip): pypi.org, files.pythonhosted.org.
  - ascom-standards.org: unrelated to ESP toolchain; add only if the project needs ASCOM docs/downloads (user-specified).
  - Marketplace already allowed; rust-analyzer VS Code extension comes from there (binary bundled).
- Best practice: install rustup/espup/espflash/esp-generate in the Dockerfile (build time, no firewall), so runtime allowlist only needs crates.io + static.crates.io + GitHub for dependency fetches. Persist ~/.cargo and ~/.rustup in volumes, or bake them.

## 3. USB passthrough: Windows -> WSL2 -> container
1. Windows (admin PowerShell): `winget install usbipd`. `usbipd list` -> find 303a:1001 "USB Serial Device / USB JTAG/serial debug unit", note BUSID (e.g. 4-2).
2. One-time: `usbipd bind --busid 4-2` (admin; persists across reboot).
3. `usbipd attach --wsl --busid 4-2` (non-admin ok). Use `--auto-attach` to reattach automatically on re-enumeration/replug.
4. In WSL: `lsusb`, `ls /dev/ttyACM*`. The S3 native USB-Serial-JTAG is CDC-ACM -> /dev/ttyACM0 (major 166), not ttyUSB (major 188, only for CP210x/CH340 bridges). WSL kernel 6.18 (current MS kernel) has usbip vhci and normally cdc_acm; if no ttyACM appears check `dmesg`/`modprobe cdc_acm` (older kernels needed a custom build).
5. WSL userspace needs the device node mapped into the container. Docker runs inside WSL2 (kernel here is microsoft); container /dev is a private tmpfs, so a plain `--device=/dev/ttyACM0` only works if node exists at container start and is lost on re-enumeration (new minor / new node). Options in order of robustness:
   a. `--device-cgroup-rule=c 166:* rmw` (+ `c 188:* rmw`, and `c 189:* rmw` for raw usb for probe-rs) plus `-v /dev:/dev` bind mount (so new nodes appear live) - privileged not required. Caveat: mounting host /dev shadows the container's /dev/pts, shm etc. with host's; generally works with Docker but can break tty allocation under some setups; alternative is to mount only `-v /dev/bus/usb:/dev/bus/usb` (raw USB for probe-rs/espflash libusb) and use a `--device /dev/ttyACM0` for serial.
   b. `--privileged` + `-v /dev:/dev`: simplest and works but defeats the sandbox purpose (root in container = host root in WSL VM); firewall caps are redundant then. Not recommended.
   c. Avoid container USB entirely: run espflash on Windows against the COM port, or use `espflash` via WSL outside container, build in container. Simple fallback.
6. Permissions: host node is root:dialout 0660 (gid 20 on Debian/Ubuntu). Container user `node` must be in dialout: `--group-add=dialout` (or `--group-add=20`) in runArgs, and/or `usermod -aG dialout node` in Dockerfile (gid 20 matches). Verify with `id`. udev inside the container is not used; if WSL host gid differs, use numeric gid. For probe-rs raw USB (/dev/bus/usb/BBB/DDD root:root 0664 default) install udev rule on the WSL host (`/etc/udev/rules.d/69-probe-rs.rules`, SUBSYSTEM=="usb", ATTR{idVendor}=="303a", ATTR{idProduct}=="1001", MODE="0666") or use plugdev; udev rules on WSL need `systemd=true` in /etc/wsl.conf.
7. Pitfalls:
   - Device name changes: ttyACM0 -> ttyACM1 after re-attach; bus path in /dev/bus/usb changes each attach. Don't hard-code `--device=/dev/ttyACM0` (container fails to START if absent). Use cgroup rule + /dev mount instead, or `/dev/serial/by-id/usb-Espressif_USB_JTAG_serial_debug_unit_<MAC>-if00` (requires host udev; stable, and espflash can take `--port` of it).
   - Bootloader/download mode (BOOT held + reset) and normal run mode both show 303a:1001 but re-enumerate on reset -> USB detaches; the usbipd attach drops (esp. when firmware resets via espflash `--after hard-reset`). Use `usbipd attach --wsl --auto-attach` in a spare terminal. If the app firmware itself enables USB (e.g. TinyUSB CDC) PID changes -> need separate bind.
   - Windows host must have the device not claimed by another program (serial monitor, Arduino IDE) and `usbipd bind` makes it unusable in Windows while attached.
   - Container must be (re)started AFTER attach if using `--device`. WSL idle shutdown also drops the attach.
   - Docker Desktop's own WSL distro is separate from the Ubuntu distro: usbipd attach to the specific distro (`--distribution`) or `docker-desktop`; if using Docker Desktop, attach to the distro actually running the engine. Here /dev must be that of the engine's VM.
   - Firewall: USB is unaffected; all USB is local.

## 4. Proposed diffs (NOT applied)

### Dockerfile
```diff
 RUN apt-get update && apt-get install -y --no-install-recommends \
   less \
   git \
   ...
   vim \
+  build-essential \
+  pkg-config \
+  libssl-dev \
+  libudev-dev \
+  libusb-1.0-0-dev \
+  usbutils \
+  python3-pip \
+  python3-venv \
+  curl \
+  ca-certificates \
   && apt-get clean && rm -rf /var/lib/apt/lists/*
+
+# Serial access
+RUN usermod -aG dialout node
@@ (after "Install Claude", still USER node)
+# Rust + Xtensa (ESP32-S3) toolchain, installed at build time (firewall not active)
+ENV RUSTUP_HOME=/home/node/.rustup CARGO_HOME=/home/node/.cargo
+ENV PATH=/home/node/.cargo/bin:$PATH
+RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal --default-toolchain stable \
+ && rustup component add rustfmt clippy rust-analyzer
+RUN curl -L https://github.com/esp-rs/espup/releases/latest/download/espup-x86_64-unknown-linux-gnu -o /home/node/.cargo/bin/espup \
+ && chmod +x /home/node/.cargo/bin/espup \
+ && espup install --targets esp32s3 --export-file /home/node/export-esp.sh
+RUN cargo install espflash esp-generate probe-rs-tools --locked
+RUN echo '. /home/node/export-esp.sh' >> /home/node/.zshrc
```
(Note: curl -L latest/download asset name `espup-x86_64-unknown-linux-gnu`; verify. `cargo install` takes ~10+ min; use `cargo binstall` to speed up. If image must stay arch-agnostic, substitute `uname -m`. Make ~/.cargo persist: either keep baked in image (preferred) or add a volume mount, but a volume would hide the baked contents on first mount only if empty-populated - named volumes copy image content on first use.)

### devcontainer.json
```diff
     "runArgs": [
         "--name=devcontainer-focuser",
         "--cap-add=NET_ADMIN",
-        "--cap-add=NET_RAW"
+        "--cap-add=NET_RAW",
+        "--group-add=dialout",
+        "--device-cgroup-rule=c 166:* rmw",
+        "--device-cgroup-rule=c 188:* rmw",
+        "--device-cgroup-rule=c 189:* rmw"
     ],
+    "mounts": [ ... existing ...,
+        "source=/dev,target=/dev,type=bind",   // or narrower: /dev/bus/usb + /dev/serial
+    ],
@@ extensions
-                "eamodio.gitlens"
+                "eamodio.gitlens",
+                "rust-lang.rust-analyzer",
+                "tamasfe.even-better-toml",
+                "probe-rs.probe-rs-debugger"
@@ containerEnv
+        "RUSTUP_HOME": "/home/node/.rustup",
+        "CARGO_HOME": "/home/node/.cargo"
```
Risk: bind-mounting host /dev over container /dev. If it misbehaves (terminals/pts), drop to narrower mounts: `source=/dev/bus/usb,target=/dev/bus/usb,type=bind` plus (plug-then-start) `--device=/dev/ttyACM0`, or fall back to `--privileged` (not recommended). The eslint/prettier extensions/settings (formatOnSave with prettier default formatter) are JS-oriented; for Rust set `"[rust]": {"editor.defaultFormatter":"rust-lang.rust-analyzer"}` and `rust-analyzer.check.allTargets=false`, `rust-analyzer.cargo.target="xtensa-esp32s3-none-elf"`.

### init-firewall.sh
```diff
 for domain in \
     "registry.npmjs.org" \
     "api.anthropic.com" \
     "sentry.io" \
     "statsig.com" \
     "marketplace.visualstudio.com" \
     "vscode.blob.core.windows.net" \
-    "update.code.visualstudio.com"; do
-    echo "Resolving $domain..."
-    ips=$(dig +noall +answer A "$domain" | awk '$4 == "A" {print $5}')
+    "update.code.visualstudio.com" \
+    "static.rust-lang.org" \
+    "sh.rustup.rs" \
+    "index.crates.io" \
+    "static.crates.io" \
+    "crates.io" \
+    "docs.rs" \
+    "dl.espressif.com" \
+    "docs.espressif.com" \
+    "docs.esp-rs.org" \
+    "objects.githubusercontent.com" \
+    "release-assets.githubusercontent.com" \
+    "raw.githubusercontent.com" \
+    "codeload.github.com" \
+    "ascom-standards.org" \
+    "pypi.org" \
+    "files.pythonhosted.org"; do
+    echo "Resolving $domain..."
+    # CDN hosts rotate IPs: resolve several times and union the answers
+    ips=$(for i in 1 2 3 4; do dig +noall +answer A "$domain" | awk '$4 == "A" {print $5}'; sleep 0.3; done | sort -u)
```
and make `ipset add` tolerant of duplicates: `ipset add -exist allowed-domains "$ip"` (also for the GitHub CIDRs, since aggregate/overlap with domain IPs would error "already added"; currently `set -e` would abort the script on a duplicate IP inside an existing CIDR? hash:net rejects only exact duplicates, so -exist is the safe fix). Consider dropping pypi.org/files.pythonhosted.org/docs.*/dl.espressif.com if only no_std esp-hal is used (smaller attack surface). If a domain fails to resolve the script exits 1 -> keep list to real hostnames (verify `ascom-standards.org` resolves; bare apex may need `www.`).

## 5. Verification checklist after rebuild
`rustc +esp --version; espup --version; espflash --version; id | grep dialout; lsusb; ls -l /dev/ttyACM*; espflash board-info --port /dev/ttyACM0; cargo search serde (tests crates.io through firewall)`.
