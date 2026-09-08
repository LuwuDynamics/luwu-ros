# 🚀 CM5 ROS Image — All‑in‑One ROS Environment for XGO Series

> **Next‑Generation Robot Operating System Image for Raspberry Pi Compute Module 4 / 5 — Purpose‑Built for Luwu‑OS / XGO Quadruped Robot Dogs**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![ROS](https://img.shields.io/badge/ROS-Lyrical-blue)](https://www.ros.org/)
[![Platform](https://img.shields.io/badge/Platform-CM4%2FCM5-brightgreen)](https://www.raspberrypi.com/products/compute-module-5/)

> **📖 中文版请见 [README.zh.md](README.zh.md)**

---

## 📥 Download

> 📌 **Current Release: `luwu_os_dog v0.1`** — *First public pre‑release for quadruped robot dog*, **Early Alpha**, for evaluation only — **not production‑ready**.

The system image exceeds GitHub's **2 GiB per‑file release limit**, so the GitHub asset upload is skipped and the pre‑built image is hosted on **ModelScope (魔塔社区)**:

**⬇️ [Download `luwu_os_dog_0.1.img.tar.gz`](https://modelscope.cn/api/v1/datasets/wjjook/luwu_ros/repo?Revision=master&FilePath=luwu_os_dog_0.1.img.tar.gz)**

### 🚀 Flash & First Boot
1. Download and extract the `tar.gz` archive to obtain the `.img` image file.
2. Write the `.img` to an **SD card** (or eMMC) using [Raspberry Pi Imager](https://www.raspberrypi.com/software/) or [balenaEtcher](https://etcher.balena.io/).
3. Insert the card into a **CM4 / CM5** and power on — the root filesystem **auto‑expands on first boot**.
4. Connect to your WiFi network through the **on‑board network configuration UI**, then start developing.

---

## 📋 Overview

This repository hosts the **Luwu‑OS ROS 2 Image**, a pre‑configured, ready‑to‑flash operating system image designed for running **ROS 2** on the **Raspberry Pi Compute Module 4 / CM5**, purpose‑built for **Luwu‑OS quadruped robot dog** hardware.

| Item | Value |
|------|-------|
| 🧱 **Base OS** | Ubuntu 26.04 LTS |
| 🤖 **ROS** | ROS 2 Lyrical |
| 📦 **Current Release** | `luwu_os_dog v0.1` (Early Alpha) |

### ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🐧 **Optimized OS** | Ubuntu 26.04 LTS, tuned for robot embedded workloads |
| 🤖 **ROS 2 Lyrical** | Pre‑installed ROS 2 Lyrical, with common ROS 2 libraries & one simple demo example |
| 🦾 **Robot Control Stack** | Pre‑configured motor driver, GPIO peripherals, RL training sample code |
| ⚡ **Plug & Play** | Flash to SD / eMMC, power‑on, root filesystem auto‑expand on first boot |
| 📦 **Pre‑loaded Packages** | Basic robot‑related ROS 2 dependencies, ONNX Runtime, OpenCV |
| 📡 **Built‑in Network UI** | On‑board WiFi configuration UI after boot |

> ⚠️ **Not available in v0.1:** Over‑the‑air (OTA) updates, the full SLAM stack, and MoveIt2 (motion planning) are planned for future releases.

---

## 📦 Supported Devices

This image targets hardware running **Luwu‑OS quadruped robot dog**:

### 🐕 Hardware Platform

- Raspberry Pi Compute Module 4 (CM4)
- Raspberry Pi Compute Module 5 (CM5)

> Unified hardware abstraction layer — supports Luwu‑OS robot dog peripherals (motor, IMU, camera, SPI‑LCD, etc.).

---

## 🛠️ System Specifications

### 🔧 Core Components

| Component | Version / Detail |
|-----------|-----------------|
| **Base OS** | Ubuntu 26.04 LTS |
| **ROS** | ROS 2 Lyrical |
| **Python** | 3.10+ |
| **GPU Support** | VideoCore VII Vulkan / OpenGL ES 3.1 |

### 📦 Pre‑installed Packages (v0.1, partial)

- ROS 2 Lyrical core, common ROS 2 libraries & tooling
- Motor / servo driver & GPIO peripheral support
- Simple ROS 2 demo package (bring‑up example)
- Reinforcement‑learning (RL) training sample code
- ONNX Runtime
- OpenCV + cv_bridge
- On‑board WiFi / network configuration UI

---

## 🗺️ Roadmap

- **OTA updates** — coming in a later version
- **Full SLAM stack** — coming in a later version
- **MoveIt2 (motion planning)** — coming in a later version
- **Stable release** — after community feedback on the alpha

---

## 🤝 Contributing

Bug reports and feature requests are welcome — please open an issue on [GitHub Issues](https://github.com/LuwuDynamics/luwu-ros/issues).

---

## 📄 License

Distributed under the **MIT License**.

---

> **⭐ Star this repo** to show your support and stay updated on the latest releases!

---

<div align="center">
  <sub>Built with ❤️ for LuwuDynamics</sub>
</div>
