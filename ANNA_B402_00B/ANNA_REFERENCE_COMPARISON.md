# ANNA 参考设计对照

这份文档把目前目录里最重要的三类 `ANNA-B402` 参考放在一起对照：

- 官方模组资料
- 官方 `USB-ANNA-B4` dongle
- `ZSWatch` 历史公开硬件

## 先说结论

- 如果你要做 `ANNA-B402` PCB，**RF / 供电 / 天线 / keep-out** 还是优先看官方资料。
- 如果你要做 `软件 bring-up / board definition / 常规外设连接`，官方 `EVK-ANNA-B4` 和 `USB-ANNA-B4` 很有价值。
- 如果你要看一个“别人真的怎么把 `ANNA-B402` 接到显示屏、传感器、电池系统上”的公开例子，`ZSWatch v1` 值得参考。
- 但 `ZSWatch` 只能当**历史公开项目参考**，不能当官方推荐设计。

## 1. 参考对象总览

| 参考对象 | 性质 | 可信用途 | 不适合直接照抄的部分 |
|---|---|---|---|
| `ANNA-B402` 数据手册 + SIM | 官方主资料 | 电气边界、引脚功能、RF 要求、天线、布局 | 具体产品级外设连接 |
| `EVK-ANNA-B4` | 官方评估板 | Zephyr board、公共 pin map、调试、基础外设 | 最终产品机械/功耗方案 |
| `USB-ANNA-B4` | 官方 USB dongle | USB/串口 bring-up、LM75B、LED、Reset、调试口 | 复杂外设系统、量产产品结构 |
| `ZSWatch v1` | 公开历史项目 | 电池设备、显示、SPI/I2C/外部 Flash、按钮、振动马达等真实连接 | RF、天线、机械、任何未核实的软件 pin map |

## 2. 当前目录里的入口

- 官方总整理: [README.md](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/README.md)
- 官方 USB dongle 摘要: [USB_ANNA_B4_NOTES.md](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/USB_ANNA_B4_NOTES.md)
- 多板公共 pin map: [SHARED_PIN_ALLOCATION_TABLE.md](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/SHARED_PIN_ALLOCATION_TABLE.md)
- `ZSWatch` 历史参考索引: [references/ZSWatch_legacy_anna_nrf52833/README.md](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/references/ZSWatch_legacy_anna_nrf52833/README.md)
- `ZSWatch v1` KiCad 原理图: [references/ZSWatch_legacy_anna_nrf52833/ZSWatch-kicad/nrf-watch-kicad.kicad_sch](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/references/ZSWatch_legacy_anna_nrf52833/ZSWatch-kicad/nrf-watch-kicad.kicad_sch)
- `ZSWatch v1` PCB: [references/ZSWatch_legacy_anna_nrf52833/ZSWatch-kicad/nrf-watch-kicad.kicad_pcb](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/references/ZSWatch_legacy_anna_nrf52833/ZSWatch-kicad/nrf-watch-kicad.kicad_pcb)

## 3. 三方对照

### A. 形态与定位

| 项目 | 官方 ANNA-B402 | USB-ANNA-B4 | ZSWatch v1 |
|---|---|---|---|
| 本体 | 模组 | USB dongle | 智能手表主板 |
| 核心 | `u-blox ANNA-B402` | `ANNA-B402` 或 `ANNA-B412` | `ANNA-B402` |
| 目的 | 集成到你自己的产品里 | bring-up / demo / USB 评估 | 实际产品级公开项目参考 |
| 当前状态 | 官方文档仍可用 | 产品页已显示停售 | 历史快照，已不再主线维护 |

### B. 代码支持

| 项目 | 官方代码情况 |
|---|---|
| `ANNA-B402 / EVK-ANNA-B4` | 有官方 Zephyr BSP，可直接参考 |
| `USB-ANNA-B4` | 没看到官方专用 BSP，官方建议自己建 board definition |
| `ZSWatch v1` | 有历史 Zephyr board 定义，但和硬件存在不一致，不能无脑照抄 |

### C. 外设参考价值

| 功能 | EVK-ANNA-B4 | USB-ANNA-B4 | ZSWatch v1 |
|---|---|---|---|
| SWD | 有 | 有 | 有 |
| 串口日志 | 有 | 有，且 USB 转 UART 很方便 | 有测试/开发痕迹，但不是主价值 |
| RGB LED | 有 | 有 | 无 RGB，偏产品外设 |
| 按键 | 有 | 有 | 有多个按钮 |
| I2C 传感器 | 基础参考 | `LM75B @ 0x48` | 有 `LIS2DS12`, `MAX30101` |
| SPI 显示 | 无 | 无 | 有 |
| 外部 Flash | 无 | 无 | 有 QSPI Flash |
| 振动马达 | 无 | 无 | 有 |
| 电池/充电 | 无 | 无 | 有完整电池系统 |

## 4. 最值得抄什么

### 做母版、做多板共用

优先抄：

- 官方 `ANNA-B402` 数据手册和系统集成手册
- 官方 `EVK-ANNA-B4` 的公共 pin map 思路
- [SHARED_PIN_ALLOCATION_TABLE.md](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/SHARED_PIN_ALLOCATION_TABLE.md) 里的公共网名

### 做软件 bring-up / 串口调试

优先抄：

- 官方 `EVK-ANNA-B4` Zephyr board
- 官方 `USB-ANNA-B4` 的 `Reset + UART + SWD + LED + LM75B`

### 做穿戴/电池类产品

优先参考：

- `ZSWatch v1` 的电池、电源、显示、外部 Flash、传感器连接

但要注意：

- `ZSWatch v1` 的 RF 实现不应替代官方 RF 文档
- `ZSWatch` 的软件 board 文件有和实际硬件不一致的地方

## 5. 重要风险提示

### 风险 1：`ZSWatch v1` 硬件和 `DTS` 不完全一致

我核对后发现：

- `ZSWatch v1` 的 KiCad 硬件文件明确使用了 `u-blox ANNA-B402`
- 但它的 `smart_watch_anna_nrf52833.dts` / `pinctrl` 出现了 `P1.05` 之类对 `ANNA-B402` 来说并不自然的映射

因此，使用优先级应当是：

1. `ZSWatch v1` KiCad / PCB 作为硬件事实
2. `ZSWatch v1` DTS 仅作功能意图参考

### 风险 2：`ZSWatch v2` 已经不是 ANNA-B402

`ZSWatch-kicad-v2` 用的是：

- `u-blox NORA-B106`

所以：

- `ZSWatch-kicad-v2` 只能看系统级结构和设计风格
- 不能把它当 `ANNA-B402` 引脚参考

## 6. 我对你的实际建议

最稳妥的参考顺序：

1. 官方手册定边界  
2. 官方 `EVK/USB-ANNA-B4` 定公共接口与 bring-up  
3. `ZSWatch v1` 定复杂产品级外围连接思路  

简单说：

- **电气/RF/天线** 看官方
- **板级软件入口** 看官方 EVK
- **产品外设连接** 看 `ZSWatch v1`

## 7. 下一份速查表

如果你要直接看 `ZSWatch v1` 里哪些 `ANNA-B402` 脚接了什么，请看：

- [ZSWatch_ANNA_INTERFACE_EXTRACT.md](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/ZSWatch_ANNA_INTERFACE_EXTRACT.md)
