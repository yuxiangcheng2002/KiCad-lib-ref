# ZSWatch v1 中 ANNA-B402 接口提取

这份文档只提取 `ZSWatch v1` 里和 `ANNA-B402` 直接相关的连接。

## 先说结论

- `ZSWatch v1` 的 **KiCad 硬件文件明确使用的是 `u-blox ANNA-B402`**
- 这份提取以 `KiCad PCB` 中 `U5 = u-blox ANNA-B402` 的 pad/net 连接为准
- 同目录里的 `smart_watch_anna_nrf52833.dts` 只能当次级参考，因为它与硬件有不一致

硬件主来源：

- [references/ZSWatch_legacy_anna_nrf52833/ZSWatch-kicad/nrf-watch-kicad.kicad_pcb](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/references/ZSWatch_legacy_anna_nrf52833/ZSWatch-kicad/nrf-watch-kicad.kicad_pcb)

## 1. 模组级关键事实

- `U5` 使用 `u-blox ANNA-B402`
- `VCC` 接 `+1V8`
- `ANT_INT` 和 `ANT` 已引出并接 RF 网络
- `USBDP` / `USBDM` 未使用
- `VBUS` 在这版硬件里接到了 `GND`
- `XL1/XL2` 被复用成显示接口，不是低功耗晶体

这意味着：

- 这块板不是按“低功耗最佳实践”去保留 `XL1/XL2`
- 也不是按“保留 USB”思路做的
- 它更像一个高度定制化的产品板，而不是通用母版

## 2. ZSWatch v1 里 ANNA-B402 实际连接

| 模组脚位 | ANNA 信号 | SoC 口 | ZSWatch v1 网络 | 实际用途 |
|---|---|---|---|---|
| 5 | `ANT_INT` | - | `/ANT_INT` | RF 网络 |
| 6 | `ANT` | - | `/ANT` | RF 网络 |
| 9 | `VCC` | - | `+1V8` | 主供电 |
| 10 | `GPIO_10` | `P0.20` | `QSPI_3_RST` | 外部 Flash `RESET/SIO3` |
| 11 | `GPIO_11` | `P0.14` | `QSPI_CLK` | 外部 Flash 时钟 |
| 12 | `RESET_N` | `P0.18` | `RESET_N` | 复位 |
| 13 | `GPIO_13` | `P1.09` | `QSPI_0_SO` | 外部 Flash `SIO0` |
| 14 | `GPIO_14` | `P0.11` | `DRV_VIB_PWM` | 振动马达 PWM |
| 15 | `GPIO_15` | `P0.12` | `DRV_VIB_EN` | 振动马达使能 |
| 16 | `GPIO_16/SWO` | `P1.00` | `DISPLAY_DATA` | 显示 SPI 数据 |
| 17 | `GPIO_17/XL1` | `P0.00` | `DISPLAY_CLK` | 显示 SPI 时钟 |
| 18 | `GPIO_18/XL2` | `P0.01` | `DISPLAY_CS` | 显示片选 |
| 19 | `GPIO_19` | `P0.03` | `DISPLAY_EN` | 显示使能/电源控制 |
| 20 | `GPIO_20` | `P0.02` | `BTN_1` | 按键 1 |
| 21 | `VBUS` | - | `GND` | 未使用 USB |
| 22 | `GPIO_22/NFC1` | `P0.09` | `BTN_3` | 按键 3，复用了 NFC1 |
| 24 | `GPIO_24` | `P0.05` | `BAT_MON` | 电池分压测量 |
| 25 | `GPIO_25` | `P0.04` | `BAT_MON_EN` | 电池测量使能 |
| 27 | `GPIO_27` | `P0.31` | `5V_REG_EN` | 5V 升压使能 |
| 28 | `GPIO_28` | `P0.30` | `MAX30_INT` | `MAX30101` 中断 |
| 29 | `GPIO_29` | `P0.29` | `INT1_LIS` | `LIS2DS12` 中断 1 |
| 30 | `GPIO_30` | `P0.28` | `INT2_LIS` | `LIS2DS12` 中断 2 |
| 31 | `GPIO_31` | `P0.27` | `SDA_ANNA` | I2C SDA |
| 32 | `GPIO_32` | `P0.06` | `SCL_ANNA` | I2C SCL |
| 33 | `GPIO_33` | `P0.26` | `DISPLAY_BLK` | 显示背光 |
| 36 | `GPIO_36` | `P0.16` | `DISPLAY_DC` | 显示 D/C |
| 37 | `GPIO_37` | `P0.22` | `QSPI_1_SO` | 外部 Flash `SIO1` |
| 39 | `GPIO_39` | `P0.23` | `BTN_2` | 按键 2 |
| 40 | `GPIO_40` | `P0.15` | `QSPI_CS` | 外部 Flash CS |
| 41 | `SWDCLK` | - | `SWDCLK` | 调试 |
| 42 | `SWDIO` | - | `SWDIO` | 调试 |
| 48 | `GPIO_48` | `P0.07` | `QSPI_2_WP` | 外部 Flash `SIO2/WP` |

明确未用或悬空的脚：

- `ANT_PCB`
- `NFC2/GPIO_23`
- `GPIO_26`
- `USBDP`
- `USBDM`
- `GPIO_38`
- `GPIO_47`
- `GPIO_49`
- `GPIO_50`
- `GPIO_51`
- `GPIO_52`

## 3. 这套连接最值得抄的部分

### A. I2C 传感器主总线

| 功能 | ZSWatch v1 |
|---|---|
| SDA | `GPIO_31 / P0.27` |
| SCL | `GPIO_32 / P0.06` |

挂载外设：

- `LIS2DS12 @ 0x1D`
- `MAX30101 @ 0x57`

这组分配对你很有参考价值，因为：

- 都是 `ANNA-B402` 模组真实可用脚
- 不占 `SWD`
- 不占 `RESET_N`
- 不占常规 USB

### B. 显示接口

| 功能 | ZSWatch v1 网络 | ANNA-B402 脚 |
|---|---|---|
| SPI MOSI | `DISPLAY_DATA` | `GPIO_16 / P1.00` |
| SPI SCK | `DISPLAY_CLK` | `GPIO_17 / P0.00` |
| CS | `DISPLAY_CS` | `GPIO_18 / P0.01` |
| D/C | `DISPLAY_DC` | `GPIO_36 / P0.16` |
| EN | `DISPLAY_EN` | `GPIO_19 / P0.03` |
| BL | `DISPLAY_BLK` | `GPIO_33 / P0.26` |

但这组分配也有明显代价：

- `XL1/XL2` 被占掉
- 不适合你想做超低功耗版本的母版

所以：

- 适合抄“显示系统怎么挂”
- 不适合直接当你所有板的公共 pin map

### C. 外部 Flash

| 功能 | ZSWatch v1 网络 | ANNA-B402 脚 |
|---|---|---|
| CS | `QSPI_CS` | `GPIO_40 / P0.15` |
| CLK | `QSPI_CLK` | `GPIO_11 / P0.14` |
| IO0 | `QSPI_0_SO` | `GPIO_13 / P1.09` |
| IO1 | `QSPI_1_SO` | `GPIO_37 / P0.22` |
| IO2 | `QSPI_2_WP` | `GPIO_48 / P0.07` |
| IO3 | `QSPI_3_RST` | `GPIO_10 / P0.20` |

这部分非常值得参考，因为它证明了：

- `ANNA-B402` 足够支撑带显示和外部 Flash 的复杂产品板
- 但会快速吃掉很多 GPIO

### D. 电池测量和电源控制

| 功能 | ZSWatch v1 网络 | ANNA-B402 脚 |
|---|---|---|
| 电池检测 ADC | `BAT_MON` | `GPIO_24 / P0.05` |
| 检测使能 | `BAT_MON_EN` | `GPIO_25 / P0.04` |
| 5V 升压使能 | `5V_REG_EN` | `GPIO_27 / P0.31` |
| 振动马达 PWM | `DRV_VIB_PWM` | `GPIO_14 / P0.11` |
| 振动马达使能 | `DRV_VIB_EN` | `GPIO_15 / P0.12` |

这部分适合你做：

- 电池板
- 可穿戴
- 低功耗传感产品

## 4. 哪些地方不要直接抄

### 1. `VBUS -> GND`

在 `ZSWatch v1` 里，`ANNA-B402` 的 `VBUS` 被接到 `GND`。  
这说明这块板根本没打算使用模组 USB。

对你的新板：

- 如果要用 USB，不要抄这个
- `VBUS` 应该按官方要求接 `5 V`

### 2. `NFC1` 被改成按钮

`GPIO_22/NFC1` 在 `ZSWatch v1` 里被拿去做 `BTN_3`。

这说明：

- 产品板里确实可以复用 `NFC1`

但也意味着：

- 如果你未来想保留 NFC，就不要学这个分配

### 3. 占用了 `XL1/XL2`

显示接口吃掉了 `GPIO_17/18 = XL1/XL2`。

这会影响：

- 外部 `32.768 kHz` 晶体
- 低功耗优化空间

所以如果你要做“母版”，更推荐保留这两个脚。

### 4. `DTS` 不可直接当真值

`smart_watch_anna_nrf52833.dts` 和实际 KiCad 硬件存在明显不一致。  
例如它出现了 `P1.05` 这类对 `ANNA-B402` 模组不自然的分配。

因此：

- 看硬件连接，请优先看 KiCad
- 看 Zephyr 外设结构，再辅助看 DTS

## 5. 对你最有启发的设计思路

`ZSWatch v1` 最有价值的不是“具体每根线都照抄”，而是它证明了这几个方向可行：

- `ANNA-B402` 可以做电池供电复杂产品板
- 可以同时挂：
  显示
  I2C 传感器
  外部 Flash
  多按键
  振动马达
- 但一旦这么做，GPIO 会非常紧张

所以我对你的建议是：

- 抄它的“系统分块”
- 不直接抄它的“公共 pin map”

## 6. 对你自己的板，哪些更值得保留

相比 `ZSWatch v1`，你自己的多板母版更建议保留：

- `XL1/XL2`
- `NFC1/NFC2`
- `VBUS/USBDP/USBDM`
- 一组稳定公共 `UART`

对应的更稳妥模板仍然以：

- [SHARED_PIN_ALLOCATION_TABLE.md](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/SHARED_PIN_ALLOCATION_TABLE.md)

为主。
