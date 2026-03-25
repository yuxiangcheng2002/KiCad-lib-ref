# USB-ANNA-B4 资料与代码情况

这份笔记专门整理 `USB-ANNA-B4`，也就是你正在用的官方 USB dongle。

更新时间：
- `2026-03-21`

## 已确认的官方文档

### 1. 官方产品页

- 产品页: [USB-ANNA-B4](https://www.u-blox.com/en/product/usb-anna-b4)

从产品页可以确认：

- `USB-ANNA-B4` 是基于 `ANNA-B4` 系列的小型 USB 评估/演示板
- 核心是 `nRF52833`
- 板上带：
  USB 供电和 UART
  温度传感器
  RGB LED
  外部 SWD/J-Link 调试接口
- 有两个变体：
  `USB-ANNA-B402`
  `USB-ANNA-B412`

我在 `2026-03-21` 检查产品页时，页面显示这两个变体都标记为 `This product is not longer available`。如果你手里已经有板，当然仍然可以继续开发和参考其设计。

### 2. 官方用户指南

- 本地 PDF: [docs/USB-ANNA-B4_UserGuide_UBX-22008565.pdf](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/docs/USB-ANNA-B4_UserGuide_UBX-22008565.pdf)
- 官方 PDF: [USB-ANNA-B4 User Guide](https://content.u-blox.com/sites/default/files/documents/USB-ANNA-B4_UserGuide_UBX-22008565.pdf)

这是目前最直接、最有用的专用文档。

用户指南里明确写到：

- `USB-ANNA-B402` 是 Open CPU 版本
- `USB-ANNA-B412` 是预装 `u-connectXpress` 的版本
- `USB-ANNA-B402` 支持 `SWD`
- `USB-ANNA-B402` 可通过 `J-Link` 或模块内预刷 bootloader 经 `UART` 烧录
- 板上有 `LM75B` 温度传感器，`I2C address = 0x48`
- RGB LED 连接到：
  `GPIO_31`
  `GPIO_32`
  `GPIO_33`
- `RST` 按键直连 `RESET_N`

### 3. 用户指南里还给了原理图和装配图

用户指南目录中明确包含：

- `Figure 5 USB-ANNA-B4 schematic`
- `Figure 6 USB-ANNA-B4 assembly drawing – top view`

也就是说，虽然它不是独立发布的整套设计源文件，但官方 PDF 本身已经包含了板级原理图图页和装配图，足够拿来做接口参考和 board bring-up 对照。

## 已确认的官方代码情况

### 1. 没找到 `USB-ANNA-B4` 专名的官方板级代码目录

我在 `2026-03-21` 检查了 u-blox 官方 OpenCPU 仓库：

- 仓库: [u-blox/u-blox-sho-OpenCPU](https://github.com/u-blox/u-blox-sho-OpenCPU)

结果：

- 没有找到名为 `USB-ANNA-B4`、`USB-ANNA-B402` 或类似名字的独立 board 目录
- 能找到的是 `EVK-ANNA-B4` 的板级支持和示例

这和官方用户指南里的说法是一致的：

- 对 `USB-ANNA-B402`
  官方建议你使用 `nRF Connect SDK`
  然后“创建你自己的 board definition”
- 对旧版 `nRF5 SDK`
  官方建议“创建你自己的 board file”

所以目前的结论很明确：

- 有官方文档
- 有通用 OpenCPU 示例仓库
- 但没有发现 `USB-ANNA-B4` 专用的官方现成 BSP / board package

### 2. 官方明确推荐的代码路线

根据用户指南，`USB-ANNA-B402` 的推荐路线是：

- 首选 `nRF Connect SDK`
- 参考 `ANNA-B4 System Integration Manual`
- 参考 `u-blox-sho-OpenCPU` 仓库
- 自己建立 `USB-ANNA-B402` 对应的 board definition

## 对你最有价值的板级信息

如果你想把 `USB-ANNA-B4` 当成 bring-up 参考板，它最值得抄的是这些：

### 板上外设

- `LM75B` 温度传感器，I2C 地址 `0x48`
- RGB LED 接 `GPIO_31/32/33`
- Reset 按键直连 `RESET_N`
- 还有一个 `SW2`

### 调试/烧录

- 有 `J-Link 6-Pin Needle Adapter`
- `USB-ANNA-B402` 支持 `SWD`
- 也支持通过预装 bootloader 走 `UART` 烧录

### 通信路径

- 板上带 `FTDI` 芯片，把 USB 转成 UART
- 插到电脑后会出现串口
- 这对你做：
  log
  恢复
  简单 shell
  工厂测试
  都很方便

## 对你当前项目的实际建议

如果你现在既有自定义 `ANNA-B402` PCB，又有 `USB-ANNA-B4` dongle，我建议这样分工：

- `USB-ANNA-B4`
  用来做软件基线验证、传感器/I2C 示例验证、串口日志验证
- 自定义 PCB
  用来验证你的电源、RF、接口和机械结构

最实用的做法不是等官方给 USB dongle 专用 BSP，而是：

1. 先用 `EVK-ANNA-B4` 的板级定义跑通软件
2. 再复制出你自己的 `usb_anna_b402` 或项目专用 board definition
3. 把 `USB-ANNA-B4` 上的 LED、按钮、LM75B 映射写进 DTS / board header

## 相关官方来源

- 产品页: [USB-ANNA-B4](https://www.u-blox.com/en/product/usb-anna-b4)
- 用户指南: [USB-ANNA-B4 User Guide](https://content.u-blox.com/sites/default/files/documents/USB-ANNA-B4_UserGuide_UBX-22008565.pdf)
- OpenCPU 仓库: [u-blox/u-blox-sho-OpenCPU](https://github.com/u-blox/u-blox-sho-OpenCPU)
- ANNA-B4 系统集成手册: [ANNA-B4 System Integration Manual](https://www.u-blox.com/en/docs/UBX-21000517)
