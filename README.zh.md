# 🚀 CM5 ROS 镜像 — XGO 系列专用 ROS 一体化环境

> **专为树莓派 Compute Module 4 / 5 打造的下一代机器人操作系统镜像，为 Luwu‑OS / XGO 四足机器狗量身定制**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![ROS](https://img.shields.io/badge/ROS-Lyrical-blue)](https://www.ros.org/)
[![Platform](https://img.shields.io/badge/Platform-CM4%2FCM5-brightgreen)](https://www.raspberrypi.com/products/compute-module-5/)

> **🌐 English version available at [README.md](README.md)**

---

## 📥 下载

> 📌 **当前版本: `luwu_os_dog v0.1`** — 四足机器狗首个公开预发布,**早期 Alpha 测试版**,仅用于评估,**不可用于生产环境**。

镜像文件超出 GitHub **单文件 2 GiB** 的发布限制,因此已跳过 GitHub 附件上传,预编译镜像托管在**魔塔社区 (ModelScope)**:

**⬇️ [下载 `luwu_os_dog_0.1.img.tar.gz`](https://modelscope.cn/api/v1/datasets/wjjook/luwu_ros/repo?Revision=master&FilePath=luwu_os_dog_0.1.img.tar.gz)**

### 🚀 刷写与首次开机
1. 下载并解压 `tar.gz` 压缩包,得到 `.img` 镜像文件。
2. 使用 [Raspberry Pi Imager](https://www.raspberrypi.com/software/) 或 [balenaEtcher](https://etcher.balena.io/) 将 `.img` 写入 **SD 卡**(或 eMMC)。
3. 将存储卡插入 **CM4 / CM5** 并上电,首次开机会**自动扩展根文件系统**。
4. 通过开机后的**板载网络配置界面**连接 WiFi,即可开始开发。

---

## 📋 项目概述

本仓库提供 **Luwu‑OS ROS 2 镜像**,这是一个预配置、即刷即用的操作系统镜像,专为在**树莓派 Compute Module 4 / CM5** 上运行 **ROS 2** 而设计,并为 **Luwu‑OS 四足机器狗**硬件量身打造。

| 项目 | 版本 / 详情 |
|------|------------|
| 🧱 **基础系统** | Ubuntu 26.04 LTS |
| 🤖 **ROS** | ROS 2 Lyrical |
| 📦 **当前版本** | `luwu_os_dog v0.1`(Early Alpha) |

### ✨ 核心特性

| 特性 | 说明 |
|------|------|
| 🐧 **系统优化** | Ubuntu 26.04 LTS,针对机器人嵌入式负载调优 |
| 🤖 **ROS 2 Lyrical** | 预装 ROS 2 Lyrical,含常用 ROS 2 库与一个简单演示示例 |
| 🦾 **机器人控制栈** | 预配置电机驱动、GPIO 外设、强化学习 (RL) 训练示例代码 |
| ⚡ **即刷即用** | 刷入 SD / eMMC 上电即可,首次开机自动扩展根文件系统 |
| 📦 **预装软件包** | 基础机器人相关 ROS 2 依赖、ONNX Runtime、OpenCV |
| 📡 **板载网络界面** | 开机后提供 WiFi 配置界面 |

> ⚠️ **v0.1 暂不支持:** OTA 升级、完整 SLAM 导航栈、MoveIt2(运动规划),计划在后续版本提供。

---

## 📦 支持设备

本镜像针对运行 **Luwu‑OS 四足机器狗**的硬件:

### 🐕 硬件平台

- 树莓派 Compute Module 4 (CM4)
- 树莓派 Compute Module 5 (CM5)

> 统一的硬件抽象层——支持 Luwu‑OS 机器狗外设(电机、IMU、摄像头、SPI‑LCD 等)。

---

## 🛠️ 系统规格

### 🔧 核心组件

| 组件 | 版本 / 详情 |
|------|------------|
| **基础系统** | Ubuntu 26.04 LTS |
| **ROS** | ROS 2 Lyrical |
| **Python** | 3.10+ |
| **GPU 支持** | VideoCore VII Vulkan / OpenGL ES 3.1 |

### 📦 预装软件包(v0.1,部分)

- ROS 2 Lyrical 核心、常用 ROS 2 库与工具
- 电机 / 舵机驱动及 GPIO 外设支持
- 简单 ROS 2 演示包(上电启动示例)
- 强化学习 (RL) 训练示例代码
- ONNX Runtime
- OpenCV + cv_bridge
- 板载 WiFi / 网络配置界面

---

## 🗺️ 路线图

- **OTA 升级** — 计划在后续版本推出
- **完整 SLAM 导航栈** — 计划在后续版本推出
- **MoveIt2(运动规划)** — 计划在后续版本推出
- **稳定版发布** — 收集社区对 Alpha 版的反馈后推出

---

## 🤝 贡献指南

欢迎各种形式的贡献!Bug 反馈与功能建议请到 [GitHub Issues](https://github.com/LuwuDynamics/luwu-ros/issues) 提交。

---

## 📄 许可协议

基于 **MIT 协议** 开源。

---

> **⭐ 收藏本仓库**,表达您的支持并第一时间获取最新版本更新!

---

<div align="center">
  <sub>为 LuwuDynamics 倾情打造 ❤️</sub>
</div>
