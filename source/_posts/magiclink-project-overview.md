---
title: 基于 ESP32 的无线调试器
date: 2026-12-29 18:00:00
tags:
  - 开发板
  - 嵌入式
  - ESP32
  - GitHub
  - 无线调试器
---

MagicLink 是基于 ESP32-S3 的无线调试器。ESP32-S3 通过 SWD 连接目标 STM32，电脑或手机连上热点后，在浏览器或命令行里完成目标连接、固件烧录、GDB 调试、RTT / UART 日志查看、数据波形和内存变量观测。

仓库：<https://github.com/Mocen-Bear/MagicLink>

## 一、做了什么

- **ESP32-S3 固件**：ESP-IDF 6.1 工程，16 MB Flash、八线 PSRAM、240 MHz；`ota_0` / `ota_1` 双应用分区，支持网页 OTA；CPU0 负责网络与网页资源，CPU1 负责 SWD / GDB / 目标访问。
- **Wi-Fi 与热点**：默认开启 AP 热点，连上后可用 `http://magiclink.lan/` 访问网页；支持网页改热点名和密码，支持单独配置 STA 加入外部路由器并保存在 NVS、按 device_id 自动分配 AP 信道；提供 `GET/PUT /api/v1/network`。
- **目标连接与运行控制**：通过 SWD 连接 STM32F407，支持连接、断开、暂停、继续、复位，接口为 `POST /api/v1/target/*`。
- **GDB 调试**：GDB TCP 端口 3333，支持 VS Code Cortex-Debug；支持基本运行控制、寄存器与内存访问；硬件断点用 Cortex-M FPB，软件断点写 Thumb BKPT `0xbe00`、清除时恢复原指令，Z2 / Z3 / Z4 分别对应写、读、访问观察点。
- **固件烧录**：支持浏览器上传 ELF、命令行脚本和 GDB load 三种方式；浏览器本地解析 ELF 提取 Flash 地址和数据段，设备端边收边烧不缓存完整固件；烧录前校验目标、地址范围、段长度、段重叠和 SHA-256，烧录后读回校验。接口为 `POST /api/v1/flash/jobs`、`PUT /api/v1/flash/jobs/{id}/segments/{segment_id}`、`GET /api/v1/jobs/{id}`。
- **RTT / UART 日志与波形**：支持 RTT 调试日志和 UART 串口日志，两个 RTT 上行通道可分别配置为日志或数据；设备原样透传原始字节不解析协议，浏览器端支持 JustFloat 与 CSV 解析绘图、暂停、清空、曲线显隐和导出。接口为 `GET /api/v1/channels`、`PUT /api/v1/uart/{id}/config`、`PUT /api/v1/rtt/config` 和 WebSocket `/api/v1/stream`。
- **内存变量观测**：支持目标运行中按固定周期读取内存，可直接填地址和数据类型，也可在浏览器解析 ELF / DWARF 后按变量名选择；支持全局变量、静态变量、数组、结构体和整数、浮点、枚举；最多 32 个地址范围，每轮合计不超过 1 KiB。接口为 `POST /api/v1/memory/read`、`POST /api/v1/samplers`、`GET /api/v1/samplers/{id}`、`DELETE /api/v1/samplers/{id}`。
- **Web 控制页面**：网页打包进固件，分探针页、终端页和设备页，分别负责目标控制与变量采样、日志与绘图、概览与网络与固件更新。
- **控制权与多客户端**：同一时刻只允许一个控制者，支持最多 3 个只读观察者；控制席被占用时新客户端会收到 `connection_busy` 并可切换为只读观察者；观察者可看状态、日志、波形和采样数据，但不能修改设备、烧录或复位；HTTP 修改请求需携带 `X-MagicLink-Connection` 和 `X-MagicLink-Request` 标头，并支持请求去重。
- **OTA 升级**：支持网页上传 ESP32 固件升级，双分区 OTA 与启动失败回滚；升级期间暂停 RTT / 内存采样，UART 继续接收。接口为 `/api/v1/ota/*`。

## 二、怎么操作

1. 用 `build/magiclink.bin` 烧录 ESP32-S3（地址 `0x10000`），或自行 `idf.py build`；
2. 连上热点（热点名与密码见仓库 README）；
3. 浏览器打开 `http://magiclink.lan/`；
4. 探针页连接 STM32，终端页配置 RTT / UART 并订阅，绘图页选数据源和解析格式。

ESP32-S3 与 STM32 至少接 `SWDIO / SWCLK / GND`；当前 `sdkconfig.defaults` 使用 SWCLK = GPIO12、SWDIO = GPIO11，换板前先确认。

## 三、让 AI 读取数据

唯一的数据通道是 WebSocket `ws://192.168.4.1/api/v1/stream`，无需仓库目录，电脑或手机连上热点后，用 Node.js 18+ 或 Python 3.9+（`pip install websockets`）即可读取设备数据。
