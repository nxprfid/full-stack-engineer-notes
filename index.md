---
layout: home

hero:
  name: "嵌入式开发笔记"
  text: "从芯片到云端 · 全栈嵌入式知识库"
  tagline: "7+ 芯片平台 · 10+ 无线协议 · 38 篇实战笔记 · 持续更新"
  actions:
    - theme: brand
      text: 开始阅读
      link: /IoT_note/BLE/BLE
    - theme: alt
      text: 查看简历
      link: /resume
    - theme: alt
      text: 查看 GitHub
      link: https://github.com/nxprfid/full-stack-engineer-notes

features:
  - title: 🧩 多平台芯片开发
    details: 覆盖 STM32、GD32、PY32、PHY6252、杰理 AC6951C、Beken、WISE WS8100 等 7 个系列 MCU，从寄存器、外设到 SDK 的完整实战笔记。
    link: /Chips/STM32_note/keysking
  - title: 📡 无线与物联网协议
    details: Wi-Fi、BLE、BLE Mesh、Matter、星闪 NearLink、DMX512、EtherCAT、MQTT 等协议实战，涵盖广播、组网、配网、OTA 与低功耗设计。
    link: /IoT_note/BLE/BLE
  - title: ⚙️ 实时操作系统
    details: FreeRTOS、RT-Thread、uCOS-III、lwIP 等 RTOS 笔记，任务调度、信号量、消息队列与网络协议栈应用。
    link: /RTOS_note/freeRTOS
  - title: 🐧 嵌入式 Linux
    details: 系统编译、设备树、内核与驱动开发、多芯片平台移植实战，累计编译 9+ 款芯片、5 种系统。
    link: /Linux_note/编译系统笔记
  - title: 🔧 硬件设计能力
    details: Altium Designer 24 多层板 PCB 设计、电路设计与芯片选型笔记，PCB 产品投产 15+ 项。
    link: /AD_note/AD笔记
  - title: 🧠 多语言与生态
    details: C/C++、Python、Lua、MicroPython 多语言开发，覆盖 ESP-IDF、Arduino、Jetson Edge AI 等生态。
    link: /Languages/C_note/C
---

<br>

## 🎯 芯片覆盖总览

| 芯片系列 | 厂商 | 笔记重点 |
| :--- | :--- | :--- |
| STM32 | ST | 物联网开发（STM32WLE5）、竞赛实战 |
| GD32 | 兆易创新 | GD32VW553、DMA/中断、LCD 驱动 |
| PY32 | 普冉半导体 | SK6812 RGBW 灯带驱动、灯效算法 |
| PHY6252 | 奉加微电子 | BLE Mesh、超低功耗（0.8μA）、OTA |
| AC6951C | 杰理科技 | 音频 SDK、BLE、DMX512 舞台灯控 |
| Armino | 博通集成（Beken） | BLE 协议栈、GATT 服务开发 |
| WS8100 | 维晟智能 | BLE Mesh 组网、低功耗方案 |

## 🛠 技术栈速览

- **开发语言**：C/C++、Python、Lua、MicroPython
- **开发环境**：Keil、STM32CubeMX/CubeIDE、ESP-IDF、Arduino、VS Code
- **操作系统**：FreeRTOS、RT-Thread、uCOS-III、嵌入式 Linux（内核/驱动/设备树）
- **无线协议**：Wi-Fi、BLE、BLE Mesh、Matter、星闪 NearLink、2.4G 私有协议
- **有线与外设**：DMX512、EtherCAT、UART、I2C、SPI、PWM、WS2812/SK6812
- **云与平台**：MQTT、Home Assistant、Node-RED、Jetson Edge AI

<br>

> 本站点使用 VitePress 构建，全部笔记基于真实项目与竞赛经验整理，持续更新中。
