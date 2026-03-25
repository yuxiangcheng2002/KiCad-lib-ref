# ZSWatch Legacy ANNA/nRF52833 Reference

这份参考来自公开 GitHub 项目 `ZSWatch/ZSWatch` 的历史快照：

- 仓库: [ZSWatch/ZSWatch](https://github.com/ZSWatch/ZSWatch)
- 固定快照: [1dc5b7049cc49485a34f9fb59762cea9a11dea58](https://github.com/ZSWatch/ZSWatch/tree/1dc5b7049cc49485a34f9fb59762cea9a11dea58)

## 为什么把它放进来

这是我目前找到的、公开可访问的、和 `ANNA-B402 / nRF52833` 最接近的一套历史硬件参考之一：

- 有 `KiCad` 工程
- 有 `Zephyr` 板级定义
- 有导出的原理图 PDF

其中要特别区分：

- `ZSWatch v1` 的 `KiCad` 硬件文件明确使用了 `u-blox ANNA-B402`
- `ZSWatch v2` 已经迁移到 `u-blox NORA-B106`

虽然它不是 u-blox 官方参考板，也不是当前仍在维护的主线设计，但对下面这些事情很有参考价值：

- 看公开项目是怎么围绕 `ANNA/nRF52833` 做板级设计的
- 对照 `Zephyr DTS` 和真实硬件连接
- 参考显示、SPI、I2C、按键、电池测量这类外围怎么接

但也要注意：

- 这套参考里 `DTS/pinctrl` 和 `KiCad` 硬件并不是完全一致
- 如果你要确认真实接线，应优先以 `KiCad/PCB` 为准

## 为什么说它是“历史快照”

`ZSWatch` 当前主线已经迁移到 `u-blox NORA-B10 / nRF5340`。  
在后续提交里，作者明确删除了和早期 `nRF52833` 版本有关的文件：

- 删除提交: [60ea0ec16a737861d294e143cd663c144c5acb68](https://github.com/ZSWatch/ZSWatch/commit/60ea0ec16a737861d294e143cd663c144c5acb68)

提交说明里写的是：

`Cleanup and remove things related to v1 with nRF52833 MCU.`

所以这里收录的是一个“仍然有用，但不代表当前主线”的参考版本。

## 当前目录包含什么

- `ZSWatch-kicad/`
  旧版 KiCad 工程
- `ZSWatch-kicad-v2/`
  第二版 KiCad 工程
- `schematic/`
  导出的原理图 PDF
- `zephyr_board/smart_watch_anna_nrf52833/`
  旧版 Zephyr board 定义
- `context/`
  旧快照的顶层 README 和硬件图片，用来补全这版板子的历史上下文

## 仓库里显式带 `ANNA` 的文件

在这个历史快照里，文件名层面显式带 `ANNA` / `smart_watch_anna` 的主要就是下面这组：

- `app/boards/arm/smart_watch_anna_nrf52833/Kconfig`
- `app/boards/arm/smart_watch_anna_nrf52833/Kconfig.board`
- `app/boards/arm/smart_watch_anna_nrf52833/Kconfig.defconfig`
- `app/boards/arm/smart_watch_anna_nrf52833/board.cmake`
- `app/boards/arm/smart_watch_anna_nrf52833/smart_watch_anna_nrf52833-pinctrl.dtsi`
- `app/boards/arm/smart_watch_anna_nrf52833/smart_watch_anna_nrf52833.dts`
- `app/boards/arm/smart_watch_anna_nrf52833/smart_watch_anna_nrf52833.yaml`
- `app/boards/arm/smart_watch_anna_nrf52833/smart_watch_anna_nrf52833_defconfig`

这些都已经收录在：

- [zephyr_board/smart_watch_anna_nrf52833](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/references/ZSWatch_legacy_anna_nrf52833/zephyr_board/smart_watch_anna_nrf52833)

## 为什么还额外收录 KiCad 和 context

虽然 `KiCad` 工程目录本身文件名不带 `ANNA`，但它们和上面的 `smart_watch_anna_nrf52833` 板定义属于同一个历史快照、同一个硬件阶段，所以我一并收进来了，便于你：

- 对照硬件和 Zephyr pin mapping
- 看 schematic / PCB 和 DTS 是否一致
- 参考当时的真实板子形态、调试方式和器件布局

## 最值得先看的文件

- [zephyr_board/smart_watch_anna_nrf52833/smart_watch_anna_nrf52833.dts](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/references/ZSWatch_legacy_anna_nrf52833/zephyr_board/smart_watch_anna_nrf52833/smart_watch_anna_nrf52833.dts)
- [schematic/ZSWatch-kicad.pdf](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/references/ZSWatch_legacy_anna_nrf52833/schematic/ZSWatch-kicad.pdf)
- [schematic/ZSWatch-v2-kicad.pdf](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/references/ZSWatch_legacy_anna_nrf52833/schematic/ZSWatch-v2-kicad.pdf)
- [ZSWatch-kicad/nrf-watch-kicad.kicad_sch](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/references/ZSWatch_legacy_anna_nrf52833/ZSWatch-kicad/nrf-watch-kicad.kicad_sch)
- [ZSWatch-kicad-v2/ZSWatch.kicad_sch](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/references/ZSWatch_legacy_anna_nrf52833/ZSWatch-kicad-v2/ZSWatch.kicad_sch)
- [context/README_snapshot.md](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/references/ZSWatch_legacy_anna_nrf52833/context/README_snapshot.md)
- [context/pcb.jpg](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/references/ZSWatch_legacy_anna_nrf52833/context/pcb.jpg)
- [context/in_use.jpg](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/references/ZSWatch_legacy_anna_nrf52833/context/in_use.jpg)

## 使用建议

- 把它当“公开项目参考”，不要当“官方推荐原理图”
- 优先参考：
  电源分块
  SPI / I2C 外设连接
  Zephyr pin mapping
  调试与 bring-up 思路
- 不要直接照抄：
  RF 结构
  天线实现
  机械尺寸
  电池/充电系统

RF 和模组布局仍然优先以你当前目录中的官方资料为准：

- [docs/ANNA-B402_DataSheet_UBX-20032372.pdf](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/docs/ANNA-B402_DataSheet_UBX-20032372.pdf)
- [docs/ANNA-B4_System_Integration_Manual_UBX-21000517.pdf](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/docs/ANNA-B4_System_Integration_Manual_UBX-21000517.pdf)
