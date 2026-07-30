
# 🚀 CM5 ROS Image — All-in-One ROS Environment for XGO Series

> **Next-Generation Robot Operating System Image for Raspberry Pi Compute Module 5 — Purpose-Built for XGO Robotic Dogs**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![ROS](https://img.shields.io/badge/ROS-Lyrical-blue)](https://www.ros.org/)
[![Platform](https://img.shields.io/badge/Platform-CM5-brightgreen)](https://www.raspberrypi.com/products/compute-module-5/)

> **📖 中文版请见 [README.zh.md](README.zh.md)**

---

## 📋 Overview

This repository hosts the **CM5 ROS Image**, a pre-configured, ready-to-flash operating system image designed specifically for running ROS (Robot Operating System) on the **Raspberry Pi Compute Module 5 (CM5)**, fully compatible with selected **XGO robotic dog models**.

### ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🐧 **Optimized OS** | Lightweight Linux system tailored for CM5, pre-tuned for real-time robotics workloads |
| 🤖 **ROS Lyrical** | Pre-installed with the latest ROS Lyrical release |
| 🦾 **XGO SDK Integrated** | Built-in drivers, SDKs, and control libraries for all XGO robot dog models |
| ⚡ **Plug & Play** | Flash to CM5 eMMC, boot, and start developing — zero configuration needed |
| 📦 **Pre-loaded Packages** | SLAM, navigation, computer vision, motion planning, and more |
| 🔄 **Over-the-Air Updates** | OTA update support for continuous improvement |

> **🚧 Status: Coming Soon**
>
> This repository is currently under active development. The first public release is being prepared. Star and watch this repo to get notified!

---

## 📦 Supported Devices

This image is designed to be compatible with the following **XGO series robotic dog models**:

### 🐕 XGO Series

| Model | Notes |
|-------|-------|
| **XGO Lite3** | Lightweight 12DOF robot dog |
| **XGO Mini2S** | Compact 12DOF robot dog |
| **Mini2SW** | Compact 12DOF wheeled robot dog |

### 🔌 Compatibility Layer

All supported models leverage a unified abstraction layer, making it easy to write code that works across different XGO variants with minimal modification.

---

## 🛠️ System Specifications

### 🔧 Core Components

| Component | Version / Detail |
|-----------|-----------------|
| **Base OS** | Ubuntu 26.04 LTS (Lyrical) |
| **ROS** | Lyrical |
| **Kernel** | Real-time patched Linux kernel (PREEMPT_RT) |
| **Python** | 3.10+ |
| **GPU Support** | VideoCore VII Vulkan / OpenGL ES 3.1 |

### 📦 Pre-installed Packages (Partial)

```
- SLAM Toolbox / Cartographer / Gmapping
- Nav2 (ROS 2 Navigation Stack)
- MoveIt2
- OpenCV + cv_bridge
- TensorFlow Lite / ONNX Runtime
- Depth camera drivers (Intel RealSense / OAK-D)
- LiDAR support (RPLIDAR, YDLIDAR, etc.)
- XGO Control SDK + ROS Wrappers
- WebSocket bridge for remote control
- ... and more
```

---

## 🚀 Getting Started (Coming Soon)

Detailed flashing and setup instructions will be provided upon release.

```bash
# Example flash command (via rpiboot)
# Detailed guide will be available at launch
```

## 🤝 Contributing

We welcome contributions! Whether it's bug reports, feature requests, or code contributions — check out our guidelines (coming soon).

---

## 📄 License

Distributed under the **MIT License**. See [LICENSE](LICENSE) for more information.

---

## 📬 Contact & Community

- **GitHub Issues** — Bug reports & feature requests

---

> **⭐ Star this repo** to show your support and stay updated on the latest releases!

---

<div align="center">
  <sub>Built with ❤️ for LuwuDynamics</sub>
</div>
