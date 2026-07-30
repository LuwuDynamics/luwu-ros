# 🚀 CM5 ROS 镜像 — XGO 系列专用 ROS 一体化环境

> **专为树莓派 Compute Module 5 打造的下一代机器人操作系统镜像，全面适配 XGO 四足机器人**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![ROS](https://img.shields.io/badge/ROS-Lyrical-blue)](https://www.ros.org/)
[![Platform](https://img.shields.io/badge/Platform-CM5-brightgreen)](https://www.raspberrypi.com/products/compute-module-5/)

> **🌐 English version available at [README.md](README.md)**

---

## 📋 项目概述

本仓库提供 **CM5 ROS 镜像**，这是一个预配置、即刷即用的操作系统镜像，专为在 **树莓派 CM5** 上运行 ROS（机器人操作系统）而设计，并全面适配 **以下 XGO 四足机器人型号**。

### ✨ 核心特性

| 特性 | 说明 |
|------|------|
| 🐧 **系统优化** | 轻量级 Linux 系统，针对 CM5 深度调优，支持实时机器人控制 |
| 🤖 **ROS Lyrical** | 预装最新 ROS Lyrical 版本 |
| 🦾 **XGO SDK 集成** | 内置全系列 XGO 机型的驱动、SDK 和控制库 |
| ⚡ **即刷即用** | 刷入 CM5 eMMC 后开机即可开始开发，零配置 |
| 📦 **预装软件包** | SLAM、导航、计算机视觉、运动规划等一应俱全 |
| 🔄 **OTA 更新** | 支持远程在线升级，持续优化体验 |

> **🚧 开发状态：即将发布**
>
> 本仓库正在积极开发中，首个公开版本正在紧锣密鼓地筹备。⭐ 收藏关注，第一时间获取发布通知！

---

## 📦 支持设备

本镜像支持以下 **XGO 系列四足机器人**：

### 🐕 XGO 系列

| 型号 | 说明 |
|------|------|
| **XGO Lite3** | 轻量型 12 自由度机器狗 |
| **XGO Mini2S** | 紧凑型 12 自由度机器狗 |
| **Mini2SW** |  紧凑型 12 自由度轮组式机器狗|

### 🔌 兼容层

所有支持的型号均通过统一的抽象层驱动，编写一次代码即可在多种 XGO 变体上运行，无需大量修改。

---

## 🛠️ 系统规格

### 🔧 核心组件

| 组件 | 版本 / 详情 |
|------|------------|
| **基础系统** | Ubuntu 26.04 LTS (Lyrical) |
| **ROS** | Lyrical |
| **内核** | 实时补丁 Linux 内核 (PREEMPT_RT) |
| **Python** | 3.10+ |
| **GPU 支持** | VideoCore VII Vulkan / OpenGL ES 3.1 |

### 📦 预装软件包（部分）

```
- SLAM Toolbox / Cartographer / Gmapping
- Nav2（ROS 2 导航栈）
- MoveIt2
- OpenCV + cv_bridge
- TensorFlow Lite / ONNX Runtime
- 深度相机驱动（Intel RealSense / OAK-D）
- 激光雷达支持（RPLIDAR、YDLIDAR 等）
- XGO 控制 SDK + ROS 封装
- WebSocket 远程控制桥接
- …… 更多
```

---

## 🚀 快速开始（即将发布）

详细的刷写和配置说明将在发布时提供。

```bash
# 示例刷写命令（通过 rpiboot）
# 详细指南将在发布时提供
```

## 🤝 贡献指南

欢迎各种形式的贡献！无论是问题反馈、功能建议还是代码贡献——请查阅我们的贡献指南（即将发布）。

---

## 📄 许可协议

基于 **MIT 协议** 开源。详见 [LICENSE](LICENSE)。

---

## 📬 联系我们

- **GitHub Issues** — 提交 Bug 与功能需求

---

> **⭐ 收藏本仓库**，表达您的支持并第一时间获取最新版本更新！

---

<div align="center">
  <sub>为 LuwuDynamics 倾情打造 ❤️</sub>
</div>
