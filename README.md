# 🚀 CM5 ROS Image — All‑in‑One ROS 2 Environment for XGO Series

> **Pre‑configured Ubuntu 26.04 + ROS 2 Lyrical + Luwu‑OS System Image for Raspberry Pi Compute Module 5 (CM4 compatible) — Built for XGO Quadruped / Wheel‑Legged Robot Dogs**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![ROS](https://img.shields.io/badge/ROS%202-Lyrical-blue)](https://www.ros.org/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04%20LTS-E95420)](https://ubuntu.com/)
[![Platform](https://img.shields.io/badge/Platform-CM5%20%2F%20CM4-brightgreen)](https://www.raspberrypi.com/products/compute-module-5/)
[![Release](https://img.shields.io/badge/Release-v0.2-orange)](CHANGELOG.md)

> **📖 中文版请见 [README.zh.md](README.zh.md)** | **📝 Full Release Notes: [CHANGELOG.md](CHANGELOG.md)**

---

## 📥 Download

> 📌 **Current Release: `v0.2` (`luwu-cm5-release.img.xz`)** — Tested on CM5 Lite + XGO‑mini2SW (`MW-7.1.3b`), with full Luwu‑OS app fixes, ALSA PortAudio, Python 3.14 YDLidar SDK, ROS 2 `dog_control` upgrades, `zram` swap, and verified first‑boot auto‑expansion.

Because the compressed image (**2.19 GiB**) exceeds GitHub Releases' **2 GiB per‑file limit**, pre‑built images are hosted on **ModelScope (魔搭社区)**:

| Version | File | Size (Compressed / Raw) | SHA256 | Download |
|---|---|---|---|---|
| **v0.2 (Latest)** | `luwu-cm5-release.img.xz` | 2.19 GiB / 8.50 GiB | `0d516c5a...db22d2` ([SHA256SUMS.txt](SHA256SUMS.txt)) | [**Direct Download**](https://modelscope.cn/api/v1/datasets/harr11tyy/luwu_ros/repo?Revision=master&FilePath=luwu-cm5-release.img.xz) · [Dataset Page](https://modelscope.cn/datasets/harr11tyy/luwu_ros/files) |
| v0.1 (Legacy Alpha) | `luwu_os_dog_0.1.img.tar.gz` | — | — | [Direct Download](https://modelscope.cn/api/v1/datasets/wjjook/luwu_ros/repo?Revision=master&FilePath=luwu_os_dog_0.1.img.tar.gz) |

### Verify Checksum

```bash
sha256sum -c SHA256SUMS.txt
# Expected:
# 0d516c5ae9fd15e316604c328fe628abc550dc17713327e043d8181309db22d2  luwu-cm5-release.img.xz
```

### 🚀 Flash & First Boot

1. **Flash directly (no decompression needed)**:
   - Use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) (*Choose OS → Use custom*) or [balenaEtcher](https://etcher.balena.io/) to write `luwu-cm5-release.img.xz` directly to any **16 GB / 32 GB / 64 GB / 128 GB** SD card (or eMMC).
2. **Power on & first‑boot initialization** (~30–40 s):
   - `rootfs-firstboot.service` automatically expands the root `ext4` partition from 8.0 GiB to fill 100% of the storage medium.
   - `sshkeys-firstboot.service` generates unique RSA / ECDSA / ED25519 SSH host keys.
   - `systemd` generates a unique `/etc/machine-id` (safe to deploy multiple robots on the same LAN).
3. **Connect to Network & SSH**:
   - **Wi‑Fi**: Connect via the on‑board SPI LCD **无线网络 / WiFi** UI (default UI language is Chinese `cn`, switchable to English `en` in **系统设置 / Settings**).
   - **Ethernet**: Plug in an Ethernet cable for automatic DHCP (`eth0`).
   - **Default SSH Credentials**: Username `luwu` / Password `luwu` (change after deployment in production environments).

---

## ✨ What's New in v0.2

See [CHANGELOG.md](CHANGELOG.md) for the complete item‑by‑item breakdown. Major improvements over `v0.1`:

- **Luwu‑OS Apps & Hardware Controls**:
  - Unified `KEYS_FIFO` bridge (`libs/ui/keys_fifo.py`) wired into **all 19 apps** (fixing inability to exit `Radar`, `Performance`, `RC Mode`, `Hotspot`, `Group Show`, and hidden apps under `luwu-launcher`), and eliminated `O_RDONLY` EOF busy‑spin loops.
  - Built native **Python 3.14 YDLidar SDK** (`_ydlidar.so` + `ydlidar.py`) and installed missing `qrcode` & `dbus-fast` packages.
  - Fixed English UI layout clipping/overlap in `DemoGridView`, plus English i18n fixes in `apps/hotspot`, `apps/rc_mode`, and `apps/ai`.
  - Fixed `apps/terminal` no‑USB‑keyboard crash, `apps/settings` chrony NTP sync & hardcoded `pi` sudo calls, `apps/network` WEP `key-mgmt`, `scripts/snap.py` `/dev/fb-spi` path, and `xgo-blockly` lazy serial initialization.
- **Audio & System Reliability**:
  - Built ALSA‑only **PortAudio v19.7.0** (`/usr/local/lib/aarch64-linux-gnu/libportaudio.so.2`), resolving Ubuntu 26.04 `PaErrorCode -9999 (PulseAudio_Initialize)` crashes across `sounddevice`, `pyaudio`, `apps/sound_locate`, and `apps/ai` (`WakeWordManager` / ASR / TTS).
  - Fixed `/etc/asound.conf` `hw_direct` card mapping (`wm8960soundcard`).
  - Added **984.5 MiB `zstd` `zram` swap** (`systemd-zram-generator`, priority 100) for 2 GB RAM workloads.
  - Upgraded CM5 4‑stage PWM fan curve (`36°C=80`, `40°C=100`, `52°C=135`, `58°C=180`).
  - Added `/etc/udev/rules.d/99-vcio.rules` (`0660 root:video`) so non‑root `luwu` can run `vcgencmd`.
  - Added serial contention lock in `luwu-undervolt-monitor.py` so battery polling yields cleanly when ROS 2 / RL holds `/dev/ttyAMA0`, and tightened `/tmp/luwu_run.fifo` to `0660 root:luwu`.
  - Unified `root` and `luwu` Python 3.14 packages (removed 816 MB duplicate `~/.local` packages & version conflicts).
- **ROS 2 & RL Stack**:
  - Hardened `dog_control` (`threading.Lock`, timer leak fix, `cog_z` default `98.0`, optional `cmd_vel_timeout`, `MW*` firmware calibrated IMU fallback, `/dog_control/set_wheel_mode` & `/dog_control/set_wheel_speed` services, clean `SIGINT`/`SIGTERM` shutdown).
  - Auto‑sourced `dog_control/install/setup.bash` in `~/.bashrc` and pre‑installed 6 `rqt` plugins (`rqt_graph`, `rqt_plot`, `rqt_topic`, `rqt_publisher`, `rqt_service_caller`, `rqt_reconfigure`).
  - Verified `dog_rl` (`run.py --selftest` 21/21 passed) and all 7 ONNX policies.

---

## 🛠️ System Specifications

| Component | Version / Detail |
|---|---|
| **Base OS** | Ubuntu 26.04 LTS (`aarch64`, Server / `multi-user.target`) |
| **Kernel** | `7.0.0-1015-raspi` |
| **ROS** | ROS 2 Lyrical (`/opt/ros/lyrical`) |
| **Python** | `3.14.4` (unified across `root` & `luwu`) |
| **Core Python Stack** | `PySide6 6.11.1`, `opencv-python 5.0.0`, `onnxruntime 1.28.0`, `protobuf 6.33.6`, `xgolib 1.1.6`, `xgoedu 2.2.0`, `xgo_blockly 1.0.6.7`, `ydlidar` |
| **Memory / Swap** | 2 GB RAM (CM5 Lite) + `984.5 MiB` `zstd` `zram` swap |
| **On‑board Display** | ST7789V `320×240` SPI LCD (`/dev/fb-spi`); HDMI console via `simplefb` |
| **Audio** | WM8960 I2S codec (`dmix` / `dsnoop` ALSA + ALSA‑only PortAudio v19.7.0) |
| **Camera** | OV5647 CSI (`libcamera` / `Picamera2`) |
| **Robot Serial Bus** | `/dev/ttyAMA0` (auto‑detects XGO MCU firmware, verified on `XGO-mini2SW` / `MW-7.1.3b`) |
| **Workspaces** | `/opt/luwu-os` (Luwu‑OS runtime), `/opt/luwu_os` (source mirror), `/home/luwu/workspace/{dog_control,dog_rl,dog_lib}` |

---

## ⚡ Quick Start

### 1. ROS 2 `dog_control`

The ROS 2 Lyrical and `dog_control` overlays are automatically sourced in interactive shells (`~/.bashrc`):

```bash
# Launch the robot dog ROS 2 control node
ros2 launch dog_control dog_control.launch.py

# Inspect active topics and services (in a second SSH terminal)
ros2 topic list
#   /dog_control/battery
#   /dog_control/cmd_vel
#   /dog_control/imu_angles

ros2 topic echo /dog_control/battery --once
ros2 topic echo /dog_control/imu_angles --once

# Wheel-legged mode services (XGO-mini2SW)
ros2 service list | grep wheel
#   /dog_control/set_wheel_mode
#   /dog_control/set_wheel_speed
```

> 💡 Because the image runs headless Ubuntu Server (no local Xorg/Wayland desktop), run `rqt` / `rqt_graph` / `rqt_plot` either from a Linux/WSL2 PC on the same LAN (same `ROS_DOMAIN_ID`) or via SSH X11 forwarding.

### 2. Reinforcement Learning (`dog_rl`)

```bash
# Run offline unit self-tests (safe — does not actuate motors)
python3 ~/workspace/dog_rl/run.py --selftest
```

7 pre‑trained ONNX policies are located in `~/workspace/dog_rl/xgo_rl/models/`. Always place the robot safely on the floor before running live walking policies.

### 3. Hardware Quick Check

```bash
vcgencmd get_throttled          # Expected: throttled=0x0
vcgencmd measure_temp           # CPU temperature
zramctl                         # Verify 984.5M zstd zram swap
arecord -l && aplay -l          # Verify WM8960 audio card
```

---

## 📦 Supported Devices

- **Raspberry Pi Compute Module 5 (CM5)** *(primary target, verified on CM5 Lite Rev 1.0)*
- **Raspberry Pi Compute Module 4 (CM4)** *(via unified device tree & hardware auto‑config)*
- **Luwu‑OS / XGO Series**: `XGO-mini`, `XGO-lite`, `XGO-mini2SW`, `XGO-mini3W`, `XGO-rider` (auto‑detected over UART)

---

## 🗺️ Roadmap

- **OTA updates** — planned for a future release
- **Full SLAM / Nav2 stack** — planned for a future release
- **MoveIt2 motion planning** — planned for a future release

---

## 🤝 Contributing

Bug reports and feature requests are welcome — please open an issue on [GitHub Issues](https://github.com/LuwuDynamics/luwu-ros/issues).

## 📄 License

Distributed under the **MIT License**. See [LICENSE](LICENSE) for details.

---

<div align="center">
  <sub>Built with ❤️ for LuwuDynamics</sub>
</div>
