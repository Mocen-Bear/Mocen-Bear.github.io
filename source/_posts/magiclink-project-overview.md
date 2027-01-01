---
title: MagicLink 项目大概是啥
date: 2026-12-29 18:00:00
tags:
  - 开发板
  - 嵌入式
  - ESP32
  - GitHub
---

MagicLink 是我这一阵子折腾的一个无线调试器项目。一句话概括：让一块 ESP32-S3 替你连上 STM32，电脑和手机通过 Wi-Fi 就能烧固件、下断点、看日志、看波形。

以前调 STM32，桌上永远是一堆线：ST-Link、USB 线、串口线、杜邦线……换个位置就得重新插一遍。MagicLink 想做的事很直接——把那根拴着电脑的线剪掉，变成一块巴掌大的小板子。

## 它能干什么

MagicLink 一端用 SWD 连着目标的 STM32，另一端自己开一个热点，你在电脑或手机浏览器里就能把调试点起来。常用的几件事它都能做：

- **烧固件**：浏览器里直接上传 ELF，它边收边烧，烧完还会读回来校验一遍；
- **GDB 调试**：开一个 3333 端口的 GDB 服务，VS Code 的 Cortex-Debug 直接连上去就能下断点、单步、看内存；
- **看日志**：RTT 两路上行通道加一路 UART，日志实时滚到屏幕上；
- **看波形**：日志里的数据用 JustFloat 或 CSV 格式送上来，页面直接画成曲线；
- **盯变量**：直接填地址，或者从 ELF 里按变量名选，设置好周期之后它就定时采样目标内存；
- **控制运行**：连接、断开、暂停、继续、复位，网页或者接口里都行。

断点这块做了两种：硬件断点走 Cortex-M 的 FPB，软件断点往目标地址里写一条 `0xbe00` 的 Thumb BKPT 指令，清除时再把原指令恢复回去。观察点也一并支持。

## 怎么用

用起来其实很简单，就三步：

1. **接三根线**：把 ESP32-S3 的 SWDIO、SWCLK、GND 和 STM32 对应的脚接上，要看串口日志就再接一根 UART RX 到 STM32 的 TX。
2. **烧一次固件**：ESP32-S3 第一次用，拿 esptool 把仓库 Release 里的固件烧进去：

   ```
   python -m esptool --chip esp32s3 -p COM7 -b 460800 write_flash --flash-mode dio --flash-size 16MB --flash-freq 80m \
     0x0 bootloader.bin \
     0x8000 partition-table.bin \
     0x10000 magiclink.bin \
     0x810000 ota_data_initial.bin
   ```

3. **连热点，开网页**：板子通电后自己会开一个热点，手机或电脑连上它（热点名和密码见 README），浏览器打开 `192.168.4.1`，点一下连接目标就通了。

之后所有的烧录、调试、看日志都在这个网页里操作，不用在电脑上装任何软件，手机平板也行。

## 硬件

板子本身很小：核心是一颗 ESP32-S3-WROOM-1 模组，配 USB-C 口、电源和几组排针，把 SWD、UART 和 3V3 引出来。原理图和 PCB 都是拿 KiCad 画的，制造文件也一起放进仓库了，想打样可以直接拿去。

## 代码

项目已经放在 GitHub 上了：

- 主仓库：[https://github.com/Mocen-Bear/MagicLink](https://github.com/Mocen-Bear/MagicLink)

仓库里是完整的 ESP-IDF 固件工程和板子的硬件文件，README 里写了详细的接线、编译和烧录步骤，感兴趣的话可以照着跑起来。
