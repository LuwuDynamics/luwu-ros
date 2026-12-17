# Changelog

All notable changes to the **Luwu‑OS CM5 ROS 2 Image** (`LuwuDynamics/luwu-ros`) are documented in this file.

---

## [v0.2] — 2026-12-17

**Image Artifact**: [`luwu-cm5-release.img.xz`](https://modelscope.cn/api/v1/datasets/harr11tyy/luwu_ros/repo?Revision=master&FilePath=luwu-cm5-release.img.xz) (`2,353,526,552` bytes / `2.19 GiB`; shrunk raw size `8.50 GiB`)  
**SHA256**: `0d516c5ae9fd15e316604c328fe628abc550dc17713327e043d8181309db22d2` ([`.sha256`](https://modelscope.cn/api/v1/datasets/harr11tyy/luwu_ros/repo?Revision=master&FilePath=luwu-cm5-release.img.xz.sha256))

### Added
- **Unified `KEYS_FIFO` bridge (`libs/ui/keys_fifo.py`)**: Shared non‑blocking `O_RDWR | O_NONBLOCK` helper with stale‑key drain and clean teardown, wired into all 19 Luwu‑OS apps (including `radar`, `perform`, `rc_mode`, `hotspot`, `group_perform`, `ai`, `ball_catch`, `ball_track`, `gesture`, `demo_page`).
- **Native Python 3.14 YDLidar SDK**: Built `_ydlidar.so` + `ydlidar.py` linked against `libpython3.14.so.1.0` and installed into `/opt/luwu-os/libs/ydlidar_sdk` (and `/opt/luwu_os` mirror).
- **ALSA‑only PortAudio v19.7.0** (`/usr/local/lib/aarch64-linux-gnu/libportaudio.so.2`): Compiled without PulseAudio/JACK/OSS to eliminate Ubuntu 26.04 `PaErrorCode -9999 (PulseAudio_Initialize)` crashes in headless Server environments.
- **`zram` compressed swap**: Installed `systemd-zram-generator` (`984.5 MiB` `zstd`, priority 100, `vm.swappiness=100`, `vm.page-cluster=0`).
- **CM5 4‑stage PWM fan curve**: Upgraded `/boot/firmware/config.txt` (and `configs/boot-config.txt`) from flat `80/80/80/80` to stepped `80 / 100 / 135 / 180` across 36 / 40 / 52 / 58 °C.
- **VideoCore udev rule**: Added `/etc/udev/rules.d/99-vcio.rules` (`0660 root:video`) so user `luwu` can execute `vcgencmd` without `sudo`.
- **ROS 2 wheel‑legged services & `rqt` plugins**: Added `/dog_control/set_wheel_mode` (`SetBool`) and `/dog_control/set_wheel_speed` (`Trigger`), auto‑sourced `dog_control/install/setup.bash` in `/home/luwu/.bashrc`, and installed `ros-lyrical-rqt-{reconfigure,service-caller,publisher,topic,plot,graph}`.
- **Python packages**: Installed `qrcode 8.3` and `dbus-fast 5.2.0` system‑wide.

### Fixed
- **App exit & CPU spin bugs**: Switched `O_RDONLY | O_NONBLOCK` FIFO opens to `O_RDWR | O_NONBLOCK` in `bluetooth_gamepad`, `joystick`, `face_follow`, `sound_locate`, and `coding`; fixed double `_stop_hotspot()` on D key in `apps/hotspot`; made `apps/radar` wait interruptible via `threading.Event` and guarded `/dev/ttyUSB0` probe before constructing `CYdLidar()`.
- **English UI & i18n**: Fixed `DemoGridView` English label clipping/overlap in `launcher/demogridview.{h,cpp}` and rebuilt `luwu_launcher`; added English translations to `apps/hotspot`, passed active language to `apps/rc_mode/templates/demo.html`, and added missing `WELCOME_VERIFY` key in `apps/ai/web_server.py`.
- **Luwu‑OS utilities**:
  - `apps/terminal/main.py`: Fixed `TypeError: open(None)` when no USB keyboard is attached.
  - `apps/settings/main.py`: Replaced hardcoded `echo pi | sudo -S` calls and switched NTP sync to `chronyc makestep` / `chrony`.
  - `apps/network/main.py`: Fixed WEP `wifi-sec.key-mgmt` (`ieee8021x` → `none`).
  - `apps/gamepad/qr_page.py`: Set `url_label` before QR rendering.
  - `apps/ai/wakeword_manager.py`: Widened `sounddevice` import error handling to catch PortAudio initialization exceptions cleanly.
  - `scripts/snap.py`: Prefer `/dev/fb-spi` over hardcoded `/dev/fb0`.
  - `xgo_blockly`: Made `XGOStatusService` lazy‑connect so `import xgo_blockly` and `xgo-blockly --help` do not grab `/dev/ttyAMA0`.
- **Audio & serial concurrency**:
  - Fixed `/etc/asound.conf` `pcm.hw_direct` (`card 0` → `card wm8960soundcard`).
  - Updated `luwu-undervolt-monitor.py` to skip battery polling when `/dev/ttyAMA0` is held by ROS 2 / RL and disabled redundant `luwu-undervolt.service`.
  - Tightened `/tmp/luwu_run.fifo` permissions from `0666` to `0660 root:luwu`.
- **ROS 2 `dog_control` & `dog_rl`**:
  - Added `threading.Lock`, `destroy_timer()` leak fix, `cog_z` default `98.0`, optional `cmd_vel_timeout`, dynamic velocity scaling, `_cb_reset` timer cancellation, `MW*` firmware IMU fallback (avoiding stale `0x65` TX buffer), `<depend>std_msgs</depend>` in `package.xml`, and clean `SIGINT`/`SIGTERM` shutdown (`rc=0`, zero tracebacks).
  - Fixed `dog_rl/run.py` standby loop (`robot.wait_error(timeout=0.5)`).
- **Python environment unification**: Removed 8 duplicate/conflicting packages from `/home/luwu/.local` (saving ~816 MB), removed `luwu-libs.pth`, and uninstalled redundant `/usr/local` `cryptography 50.0.0`, aligning `root` and `luwu` onto identical package versions.

### Image Packaging & Verification
- Deduplicated `apps/ai/msyh.ttc` via relative symlink to `../../model/msyh.ttc`, removed stale `luwo-ros.tar.gz`, cleared APT/system caches, logs, Bluetooth pairing history, Wi‑Fi credentials, AI test config, and developer traces.
- Reset first‑boot markers (`/var/lib/firstboot/.rootfs-done`, `/etc/ssh/ssh_host_*`, `/etc/machine-id`, `random-seed`), shrunk with `PiShrink -s` (preserving `rootfs-firstboot.service`) from 29.12 GiB to 8.50 GiB, compressed with `xz`, and verified end‑to‑end by flashing onto a fresh SD card and booting on CM5 Lite + XGO‑mini2SW.

---

## [v0.1] — 2026-09-08

- Initial public Early Alpha pre‑release (`luwu_os_dog_0.1.img.tar.gz`) based on Ubuntu 26.04 LTS + ROS 2 Lyrical.
