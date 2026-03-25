# ANNA-B402-00B 设计整理

这个目录现在已经整理成一个适合做 PCB 设计参考的小资料包。先说最重要的一点：

- `ANNA-B402-00B` 不是裸 MCU，而是一个基于 Nordic `nRF52833` 的 u-blox 开放式 Open CPU 无线模组。
- 你做多块板时，建议把它当成“带 RF 约束的 2.4 GHz 模组”来设计，而不是普通数字芯片。

## 目录内容

- `2026-02-04_14-19-17.kicad_sym`
  你当前的 KiCad 符号库，已经把 `SWD`、`USB`、`NFC`、`XL1/XL2` 等关键引脚引出来了。
- `footprints.pretty/ANNA-B402_UBL.kicad_mod`
  你当前的 KiCad 封装库。
- `docs/ANNA-B402_DataSheet_UBX-20032372.pdf`
  官方数据手册。
- `docs/ANNA-B4_System_Integration_Manual_UBX-21000517.pdf`
  官方系统集成手册，做 PCB 时最重要。
- `docs/EVK-ANNA-B4_UserGuide_UBX-21008123.pdf`
  官方评估板说明，可拿来抄接口和调试入口。
- `docs/USB-ANNA-B4_UserGuide_UBX-22008565.pdf`
  官方 USB dongle 用户指南。
- `MINIMAL_SYSTEM_SCHEMATIC_CHECKLIST.md`
  适合每次开新板前逐项勾选的最小系统检查清单。
- `SHARED_PIN_ALLOCATION_TABLE.md`
  适合多块板共用的推荐引脚分配表。
- `USB_ANNA_B4_NOTES.md`
  USB-ANNA-B4 的专用资料、板级信息和代码现状摘要。
- `references/ZSWatch_legacy_anna_nrf52833/`
  公开项目 `ZSWatch` 的历史快照，包含一套 `ANNA/nRF52833` 相关的 KiCad 工程、原理图 PDF 和 Zephyr board 定义。

## 快速结论

- 内核: Nordic `nRF52833`, `Arm Cortex-M4F`
- 无线: `Bluetooth 5.1 LE`，支持 `Direction Finding (AoA/AoD)`，也支持 `802.15.4` (`Thread` / `Zigbee`) 和 Nordic proprietary
- 存储: `512 kB Flash`, `128 kB RAM`
- 供电: `VCC = 1.7 V ~ 3.6 V`
- USB: 若使用 USB，`VBUS` 需要额外 `5 V`
- GPIO: `33` 个 GPIO，其中 `8` 个可做模拟功能
- NFC: `NFC1/NFC2` 可作 `13.56 MHz NFC tag`
- 尺寸: `6.5 x 6.5 x 1.2 mm`
- 温度范围: `-40 C ~ +105 C`

## 做板时最重要的信息

### 1. 电源

- 模组主电源只有一组 `VCC`，范围很宽，适合单电源系统。
- 如果你要用 USB，除了 `VCC` 之外，还要给 `VBUS` 提供 `5 V`。
- 电源完整性会直接影响 RF 和稳定性，电源去耦和走线优先参考系统集成手册里的 `VCC application circuits`。

### 2. 调试与量产下载

- 强烈建议始终把 `SWDCLK`、`SWDIO`、`GND`、`Vref/VDD_IO` 预留到测试点或 10-pin Cortex Debug 接口。
- `ANNA-B402` 支持 `SWD` 和 `SWO`，但不支持 `JTAG`。
- 如果以后要做固件恢复、量产烧录、现场调试，没有 SWD 会很难受。

### 3. 低功耗时钟

- 模组可以用内部低频时钟，也可以外接 `32.768 kHz` 低功耗晶体。
- 如果你追求最低待机功耗，或者要兼容某些第三方软件栈，比如 `Wirepas Massive`，就应当加外部 `32.768 kHz` 晶体。
- EVK 示例用的是 `32.768 kHz (20 ppm)` 晶体，配 `22 pF` 电容。
- 如果不装外部晶体，系统集成手册建议把 `XL1` / `XL2` 接地，并在软件里处理内部振荡器校准。

### 4. NFC

- `NFC1` / `NFC2` 是差分天线口，用于被动 NFC tag。
- 不用 NFC 时，这两个脚也可以当 GPIO 用，但软件配置必须一致。
- 官方特别提醒，不要在它们被配置成 GPIO 时还让外部 NFC 场耦合进来。

### 5. USB

- 从器件能力上看，`ANNA-B402` 支持 `USB 2.0 full-speed`，并且你当前符号也已经把 `USBDP` / `USBDM` / `VBUS` 引出来了。
- 但如果你是按 `ANNA-B1` 兼容布局来做可互换封装，官方迁移说明里提到 `USBDP/USBDM` 可能会被共板设计绑到 GND，这时 USB 实际不可用。
- 反过来，在系统集成手册附录的 `ANNA-B4` 原生外置天线参考设计里，又明确写了 `34/35` 脚不应接地。
- 结论：
  只做 `ANNA-B402` 专用板时，按 `ANNA-B4` 原生参考设计处理 USB。
  如果你要和 `ANNA-B1` 共用 PCB，再单独审查 USB 是否还能保留。

### 6. RF / 天线

- 这是成败关键。不要凭直觉画。
- 官方给了三套参考设计：
  `PCB 角落放置 + 内置板天线`
  `沿 PCB 边放置 + 内置板天线`
  `外置天线 + U.FL`
- 外置天线接口要求：
  `50 ohm` 阻抗
  频段 `2400 - 2500 MHz`
  推荐 `S11 < -10 dB`
  建议预留 `Pi` 匹配网络
- RF 线必须按 `50 ohm` 传输线设计。
- 官方建议同层的 trace-to-ground 间距至少为线宽的 `2x`。
- 天线净空区不要在任何层乱走线；系统集成手册附录 B 里的参考图要直接照着抄。
- 如果产品外壳是金属，优先考虑外置天线方案。

## 你当前 KiCad 库里已经确认的关键引脚

从 `2026-02-04_14-19-17.kicad_sym` 可以直接看到这些关键信号已经建好：

- 电源: `VCC`, `VBUS`, 多个 `GND`
- RF: `ANT_PCB`, `ANT_INT`, `ANT`, `ANT_GND1`, `ANT_GND2`
- 调试: `SWDCLK`, `SWDIO`, `SWO/GPIO_16`, `RESET_N`
- 低功耗时钟: `XL1/GPIO_17`, `XL2/GPIO_18`
- USB: `USBDP`, `USBDM`
- NFC: `NFC1/GPIO_22`, `NFC2/GPIO_23`
- 其余 GPIO: `GPIO_10` 到 `GPIO_52` 中的可用子集

这意味着你现在的符号库已经够做：

- 最小系统板
- USB 下载/通信板
- 仅 SWD 下载的低功耗传感板
- 外置天线板
- 带 NFC 唤醒的标签类板

## 推荐你每块板都预留的最小硬件块

- `VCC` 旁边的本地去耦电容
- `SWDIO` / `SWDCLK` / `GND` / `Vref` 测试点或调试座
- `RESET_N` 测试点，最好也给按键位
- `XL1/XL2` 的可选焊盘
- 明确的一套 RF 方案：
  内置天线参考设计
  或外置 U.FL
- 如果可能做量产，给关键电源、UART、复位留测试点

## 最值得参考的官方示例

### 1. Zephyr / nRF Connect SDK

u-blox 官方 OpenCPU 仓库里已经有 `EVK-ANNA-B4` 的板级支持，最值得直接拿来对照：

- board 名称: `ubx_evkannab4_nrf52833`
- 官方示例命令:

```bash
west build -b ubx_evkannab4_nrf52833 samples/basic/blinky
west flash
```

这个入口非常适合你做下面几件事：

- 验证自定义板的最小启动
- 对照 EVK pinctrl / dts 做 GPIO 分配
- 快速验证 SWD、LED、Button、UART 是否通

### 2. Zephyr 板级文档里已经给出的 EVK 外设映射

官方板文档里有几个很实用的参考：

- `LED0` = `P0.13`
- `LED1` = `P1.01`
- `LED2` = `P1.00`
- `BUTTON1` = `P1.01`，和绿色 LED 复用
- `BUTTON2` = `P0.02`

它的价值不是这些引脚本身，而是能帮助你理解：

- `ANNA-B402` 模组引脚号和 `nRF52833` 的 `P0.x / P1.x` 不是一个编号体系
- 做原理图时最好同时记录 “模组 pad 编号 / GPIO 名称 / SoC P0.x or P1.x”

### 3. nRF5 SDK 的 EVK 参考头文件

u-blox 官方仓库还有一个很适合抄板级定义的位置：

- `nRF5_SDK/EVK-ANNA-B402/board_files/evk_anna_b4.h`

这里面能直接看到：

- EVK 的 LED / Button 定义
- UART 默认引脚
- Arduino header 映射

如果你后面要做自己的 BSP、board header、pin map，这个文件很适合当模板。

### 4. 参考设计与 bootloader

官方 OpenCPU 仓库里还能找到：

- `zephyr/boards/arm/ubx_evkannab4_nrf52833/...`
- `zephyr/boards/u-blox/ubx_evkannab4/...`
- `zephyr/dfu_bootloaders/ANNA-B402/...`

这些内容适合在下面场景里直接借鉴：

- 自定义板 DTS / pinctrl
- 固件升级与量产流程预研
- 板级外设命名方式统一

## 我对你后续多块 PCB 的建议

- 如果板型允许，先统一一套“母版”：
  `VCC + SWD + RESET_N + 可选 XL1/XL2 + U.FL 版本 RF`
- 然后再分化成不同子板：
  极简低功耗版
  USB 版
  NFC 版
  板载天线版
- 对于板载天线版本，直接基于官方附录 B 的 corner / edge 参考设计复制，不建议二次发挥。
- 对于外置天线版本，把 RF 走线、U.FL、匹配网络、地平面结构固定成模板，后面多板复用会省很多时间。

## 官方来源

- 数据手册: https://www.u-blox.com/en/docs/UBX-20032372
- 系统集成手册: https://www.u-blox.com/en/docs/UBX-21000517
- EVK 说明: https://www.u-blox.com/en/product/evk-anna-b4
- OpenCPU 官方仓库: https://github.com/u-blox/u-blox-sho-OpenCPU

## 下一步可做

如果你愿意，我下一步可以继续帮你做其中一个：

- 生成一份 `ANNA-B402` 的“最小系统原理图检查清单”
- 生成一份“多板共用”的推荐引脚分配表
- 帮你把当前 KiCad 符号和封装再核一遍，查是否有 pad / pin / 类型定义问题
