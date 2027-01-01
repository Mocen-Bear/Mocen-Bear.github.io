---
title: MagicLink 项目大概是啥
date: 2026-12-29 18:00:00
tags:
  - 开发板
  - 嵌入式
  - ESP32
  - GitHub
---

MagicLink 是一个基于 ESP32-S3 的无线调试器：ESP32-S3 通过 SWD 连接目标 STM32，电脑或手机通过 Wi-Fi 连接 ESP32-S3，在浏览器或命令行里完成目标连接、固件烧录、GDB 调试、RTT / UART 日志查看、数据波形和内存变量观测。

## 功能

- **固件烧录**：支持浏览器上传 ELF、命令行脚本和 GDB load 三种方式；浏览器端本地解析 ELF 提取 Flash 地址和数据段，设备端边收边烧，不缓存完整固件；烧录前校验目标、地址范围、段长度、段重叠和 SHA-256，烧录后读回校验。
- **GDB 调试**：GDB TCP 端口 3333，支持 VS Code Cortex-Debug 连接；支持基本运行控制、寄存器访问和内存访问；硬件断点用 Cortex-M FPB，软件断点往目标地址写 Thumb BKPT `0xbe00`、清除时恢复原指令，不占 FPB 槽位，Z2 / Z3 / Z4 分别对应写、读、访问观察点。
- **日志**：支持 RTT 调试日志和 UART 串口日志，两个 RTT 上行通道可分别配置为日志或数据，另有一路 UART；设备原样透传原始字节，不解析协议。
- **波形**：浏览器端支持 JustFloat 和 CSV 解析与绘图，支持日志显示、波形显示、暂停、清空、曲线显隐和导出。
- **内存变量观测**：支持目标运行中按固定周期读取内存，可直接填地址和数据类型，也可在浏览器解析 ELF / DWARF 后按变量名选择，支持全局变量、静态变量、数组、结构体和整数、浮点、枚举；最多 32 个地址范围，每轮合计不超过 1 KiB。
- **运行控制**：支持目标连接、断开、暂停、继续、复位。
- **OTA 升级**：支持网页上传 ESP32 固件升级，双分区 OTA 和启动失败回滚。

## 怎么用

### 1. 接线

ESP32-S3 与 STM32 至少连接：

| ESP32-S3 | STM32 |
| --- | --- |
| SWDIO | SWDIO |
| SWCLK | SWCLK |
| GND | GND |

需要 UART 日志时再接：

| ESP32-S3 | STM32 |
| --- | --- |
| UART RX | STM32 UART TX |

### 2. 烧录 ESP32-S3

只需要 Python 3 和 esptool，不需要安装 ESP-IDF：

```
python -m esptool --chip esp32s3 -p COM7 -b 460800 write_flash --flash-mode dio --flash-size 16MB --flash-freq 80m \
  0x0 bootloader.bin \
  0x8000 partition-table.bin \
  0x10000 magiclink.bin \
  0x810000 ota_data_initial.bin
```

把命令里的 `COM7` 换成你电脑上的串口。烧录完成按一下 ESP32-S3 的 RST 或重新上电；如果连不上芯片，按住 BOOT 再按 RST 进入下载模式后重试。

### 3. 连接热点

ESP32 上电后默认开一个热点，热点名和密码见 README。电脑或手机连上这个热点后，浏览器打开 `http://192.168.4.1/`，不需要连外网，也不需要装额外软件。

网页里有探针、终端、设备几个页面：探针页负责目标控制、固件与符号、变量采样；终端页显示配置、日志、绘图和通道配置；设备页是概览、网络和固件更新。

### 4. 调试

网页里进入探针页面点击连接目标，之后烧录、调试、看日志、看波形都在这个网页里操作。

## 代码

- 主仓库：[https://github.com/Mocen-Bear/MagicLink](https://github.com/Mocen-Bear/MagicLink)
