# 🚀 CM5 ROS 镜像 — XGO 系列专用 ROS 2 一体化环境

> **专为树莓派 Compute Module 5（兼容 CM4）打造的 Ubuntu 26.04 + ROS 2 Lyrical + Luwu‑OS 系统镜像，为 XGO 四足 / 轮足机器狗量身定制**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![ROS](https://img.shields.io/badge/ROS%202-Lyrical-blue)](https://www.ros.org/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04%20LTS-E95420)](https://ubuntu.com/)
[![Platform](https://img.shields.io/badge/Platform-CM5%20%2F%20CM4-brightgreen)](https://www.raspberrypi.com/products/compute-module-5/)
[![Release](https://img.shields.io/badge/Release-v0.2-orange)](CHANGELOG.md)

> **🌐 English version available at [README.md](README.md)** | **📝 完整更新日志：[CHANGELOG.md](CHANGELOG.md)**

---

## 📥 下载

> 📌 **当前版本：`v0.2`（`luwu-cm5-release.img.xz`）** — 已在 CM5 Lite + XGO‑mini2SW（固件 `MW-7.1.3b`）真机回刷验收通过，包含全量 Luwu‑OS 应用修复、纯 ALSA PortAudio、Python 3.14 YDLidar SDK、ROS 2 `dog_control` 增强、`zram` 内存压缩交换与首启自动扩容验证。

由于压缩后镜像（**2.19 GiB**）超出 GitHub Releases **单文件 2 GiB** 的限制，预编译镜像统一托管在 **魔搭社区（ModelScope）**：

| 版本 | 文件名 | 大小（压缩 / 解压后） | SHA256 | 下载地址 |
|---|---|---|---|---|
| **v0.2（最新）** | `luwu-cm5-release.img.xz` | 2.19 GiB / 8.50 GiB | `0d516c5a...db22d2`（见 [SHA256SUMS.txt](SHA256SUMS.txt)） | [**一键直链下载**](https://modelscope.cn/api/v1/datasets/harr11tyy/luwu_ros/repo?Revision=master&FilePath=luwu-cm5-release.img.xz) · [数据集页面](https://modelscope.cn/datasets/harr11tyy/luwu_ros/files) |
| v0.1（历史 Alpha） | `luwu_os_dog_0.1.img.tar.gz` | — | — | [直接下载](https://modelscope.cn/api/v1/datasets/wjjook/luwu_ros/repo?Revision=master&FilePath=luwu_os_dog_0.1.img.tar.gz) |

### 校验文件完整性

```bash
sha256sum -c SHA256SUMS.txt
# 预期输出：
# 0d516c5ae9fd15e316604c328fe628abc550dc17713327e043d8181309db22d2  luwu-cm5-release.img.xz
```

### 🚀 刷写与首次开机

1. **直接烧录（无需提前解压）**：
   - 使用 [Raspberry Pi Imager](https://www.raspberrypi.com/software/)（选择“使用自定义镜像”）或 [balenaEtcher](https://etcher.balena.io/)，直接选中 `luwu-cm5-release.img.xz` 写入任意 **16 GB / 32 GB / 64 GB / 128 GB** SD 卡（或 eMMC）。
2. **首次开机自动初始化**（约 30–40 秒）：
   - `rootfs-firstboot.service` 自动将 `ext4` 根分区从 8.0 GiB 扩容至占满整张存储卡。
   - `sshkeys-firstboot.service` 自动生成该设备专属的 RSA / ECDSA / ED25519 SSH 主机密钥。
   - `systemd` 自动生成唯一 `/etc/machine-id`（多台机器部署在同一局域网不会冲突）。
3. **联网与 SSH 登录**：
   - **Wi‑Fi**：开机后通过板载 SPI 屏 **无线网络** 界面配网（出厂默认中文界面，可在 **系统设置** 中切换为英文 `en`）。
   - **有线网络**：插入网线即可通过 `eth0` 自动 DHCP 获取 IP。
   - **默认 SSH 账号密码**：用户名 `luwu` / 密码 `luwu`（部署到正式环境后建议修改默认密码）。

---

## ✨ v0.2 核心更新

详细条目请查阅 [CHANGELOG.md](CHANGELOG.md)。相较 `v0.1` 的核心改进如下：

- **Luwu‑OS 桌面与应用修复**：
  - 统一实现 `KEYS_FIFO` 按键桥接工具（`libs/ui/keys_fifo.py`）并接入**全部 19 个 App**，彻底解决从桌面启动 `雷达扫描`、`表演模式`、`图传模式`、`热点模式`、`群组表演` 及隐藏应用时实体按键无法退出的问题；同时修复 `O_RDONLY` 读端空转占满 CPU 的隐患。
  - 原生编译安装 **Python 3.14 版 YDLidar SDK**（`_ydlidar.so` + `ydlidar.py`），补装 `qrcode` 与 `dbus-fast`。
  - 修复英文模式下二级菜单 `DemoGridView` 文字截断与重叠问题，并补全 `hotspot`、`rc_mode`、`ai` 的英文国际化。
  - 修复无 USB 键盘时 `apps/terminal` 崩溃、`apps/settings` 硬编码 `pi` 密码与 `chrony` 校时、`apps/network` WEP 配置、`scripts/snap.py` 硬编码 `/dev/fb0` 以及 `xgo-blockly` 导入即抢占串口的问题。
- **音频与系统可靠性升级**：
  - 源码编译纯 ALSA 版 **PortAudio v19.7.0**（`/usr/local/lib/aarch64-linux-gnu/libportaudio.so.2`），彻底修复 Ubuntu 26.04 无 PulseAudio 环境下 `sounddevice` / `pyaudio` 报 `PaErrorCode -9999` 导致声源定位与 AI 语音唤醒/ASR/TTS 崩溃的问题；同步修正 `/etc/asound.conf` 中 `hw_direct` 声卡名。
  - 启用 **`984.5 MiB` `zstd` 压缩 `zram` Swap**（`systemd-zram-generator`，优先级 100），提升 2 GB 内存并发稳定性。
  - 升级 CM5 四档温控风扇曲线（`36°C=80`、`40°C=100`、`52°C=135`、`58°C=180`）。
  - 新增 `/etc/udev/rules.d/99-vcio.rules`（`0660 root:video`），普通用户 `luwu` 可直接执行 `vcgencmd`。
  - 为电量监控加入串口占用检测与文件锁，避免与 ROS 2 / RL 抢占 `/dev/ttyAMA0`；收紧 `/tmp/luwu_run.fifo` 权限至 `0660 root:luwu`。
  - 清理 `~/.local` 816 MB 重复旧包与依赖冲突，统一 `root` 与 `luwu` 的 Python 3.14 运行环境。
- **ROS 2 与强化学习栈增强**：
  - 加固 `dog_control` 节点（线程锁、修复定时器泄漏、`cog_z` 默认 `98.0`、可选 `cmd_vel_timeout`、`MW*` 固件 IMU 姿态回退读取、新增轮足服务 `/dog_control/set_wheel_mode` 与 `/dog_control/set_wheel_speed`、`SIGINT`/`SIGTERM` 零报错优雅退出）。
  - `~/.bashrc` 自动 source `dog_control` 环境，并预装 6 个常用 `rqt` 插件（`rqt_graph`、`rqt_plot`、`rqt_topic`、`rqt_publisher`、`rqt_service_caller`、`rqt_reconfigure`）。
  - 验证通过 `dog_rl`（`run.py --selftest` 21/21 通过）及全部 7 个 ONNX 策略模型。

---

## 🛠️ 系统规格

| 组件 | 版本 / 详情 |
|---|---|
| **基础系统** | Ubuntu 26.04 LTS（`aarch64`，Server / `multi-user.target`） |
| **内核版本** | `7.0.0-1015-raspi` |
| **ROS** | ROS 2 Lyrical（`/opt/ros/lyrical`） |
| **Python** | `3.14.4`（`root` 与 `luwu` 环境完全统一） |
| **核心 Python 栈** | `PySide6 6.11.1`、`opencv-python 5.0.0`、`onnxruntime 1.28.0`、`protobuf 6.33.6`、`xgolib 1.1.6`、`xgoedu 2.2.0`、`xgo_blockly 1.0.6.7`、`ydlidar` |
| **内存与 Swap** | 2 GB RAM（CM5 Lite）+ `984.5 MiB` `zstd` `zram` Swap |
| **显示输出** | ST7789V `320×240` SPI 屏（`/dev/fb-spi`）；HDMI 控制台走 `simplefb` |
| **音频** | WM8960 I2S 声卡（ALSA `dmix` / `dsnoop` + 纯 ALSA PortAudio v19.7.0） |
| **摄像头** | OV5647 CSI（`libcamera` / `Picamera2`） |
| **机器人串口** | `/dev/ttyAMA0`（自动识别 XGO 固件，已在 `XGO-mini2SW` / `MW-7.1.3b` 验证） |
| **核心目录** | `/opt/luwu-os`（运行目录）、`/opt/luwu_os`（源码副本）、`/home/luwu/workspace/{dog_control,dog_rl,dog_lib}` |

---

## ⚡ 快速上手

### 1. ROS 2 `dog_control`

交互式终端（`~/.bashrc`）已自动加载 ROS 2 Lyrical 与 `dog_control` 工作空间：

```bash
# 启动机器狗 ROS 2 控制节点
ros2 launch dog_control dog_control.launch.py

# 另开一个 SSH 终端查看话题与服务
ros2 topic list
#   /dog_control/battery
#   /dog_control/cmd_vel
#   /dog_control/imu_angles

ros2 topic echo /dog_control/battery --once
ros2 topic echo /dog_control/imu_angles --once

# 轮足模式服务（XGO-mini2SW）
ros2 service list | grep wheel
#   /dog_control/set_wheel_mode
#   /dog_control/set_wheel_speed
```

> 💡 当前镜像为无桌面 Ubuntu Server（无本地 Xorg/Wayland 桌面），如需使用 `rqt` / `rqt_graph` / `rqt_plot` 可视化，建议在同一局域网的 Linux/WSL2 电脑（保持相同 `ROS_DOMAIN_ID`）运行，或通过 SSH X11 转发。

### 2. 强化学习示例（`dog_rl`）

```bash
# 运行离线单元测试（安全，不会驱动电机）
python3 ~/workspace/dog_rl/run.py --selftest
```

7 个预训练 ONNX 策略模型位于 `~/workspace/dog_rl/xgo_rl/models/`。实机运行行走策略前请将机器狗平稳放置在地面上。

### 3. 硬件状态速查

```bash
vcgencmd get_throttled          # 正常返回 throttled=0x0
vcgencmd measure_temp           # 查看 CPU 温度
zramctl                         # 查看 984.5M zstd zram 状态
arecord -l && aplay -l          # 确认 WM8960 声卡就绪
```

---

## 📦 支持设备

- **树莓派 Compute Module 5（CM5）** *（主力适配，已在 CM5 Lite Rev 1.0 实机验收）*
- **树莓派 Compute Module 4（CM4）** *（通过统一设备树与硬件自动适配兼容）*
- **Luwu‑OS / XGO 系列机型**：`XGO-mini`、`XGO-lite`、`XGO-mini2SW`、`XGO-mini3W`、`XGO-rider`（串口自动识别）

---

## 🗺️ 路线图

- **OTA 在线升级** — 计划在后续版本提供
- **完整 SLAM / Nav2 导航栈** — 计划在后续版本提供
- **MoveIt2 运动规划** — 计划在后续版本提供

---

## 🤝 贡献指南

欢迎提交 Bug 反馈与功能建议，请前往 [GitHub Issues](https://github.com/LuwuDynamics/luwu-ros/issues)。

## 📄 许可协议

基于 **MIT 协议** 开源，详见 [LICENSE](LICENSE)。

---

<div align="center">
  <sub>为 LuwuDynamics 倾情打造 ❤️</sub>
</div>
