# ANNA-B402 多块板共用推荐引脚分配表

这份表的目标不是表达“芯片只能这么接”，而是给你做多块板时建立一套稳定母版，减少：

- 固件 board config 反复改
- 原理图网名每块都不一样
- bring-up 时找错脚
- 一块板能调，另一块板因为 pin map 变了又重来

## 设计原则

- 优先固定 `SWD`、`RESET_N`、`UART`、`I2C`、`RF`、`USB optional`、`NFC optional`
- 低功耗晶体脚 `XL1/XL2` 尽量保留，不轻易占掉
- `NFC1/NFC2` 只有在明确不做 NFC 的版本里才改作 GPIO
- `USBDP/USBDM` 只有在明确不用 USB 的版本里才允许挪作“不启用但保留焊盘”，不建议改作别的功能
- 低频/低驱动能力脚优先用于：
  `ADC`
  `按键`
  `中断`
  `片选`
  `状态输入`
- 高速或更常变动的数字接口优先放在普通 GPIO 上

## 一、固定保留，不建议改动

| 功能 | 模组脚位 | 信号名 | nRF52833 端口 | 说明 |
|---|---:|---|---|---|
| 主电源 | 9 | `VCC` | - | `1.7 V ~ 3.6 V` |
| 复位 | 12 | `RESET_N` | `P0.18` | 全系列都建议保留 |
| 低功耗晶体 | 17 | `XL1/GPIO_17` | `P0.00` | 可选 LFXO |
| 低功耗晶体 | 18 | `XL2/GPIO_18` | `P0.01` | 可选 LFXO |
| USB 5V | 21 | `VBUS` | `VBUS` | 用 USB 时必需 |
| USB D+ | 34 | `USBDP` | `USBDP` | USB 版本保留 |
| USB D- | 35 | `USBDM` | `USBDM` | USB 版本保留 |
| 调试时钟 | 41 | `SWDCLK` | `SWDCLK` | 永久保留 |
| 调试数据 | 42 | `SWDIO` | `SWDIO` | 永久保留 |
| NFC | 22 | `NFC1/GPIO_22` | `P0.09` | 有 NFC 需求时不要占用 |
| NFC | 23 | `NFC2/GPIO_23` | `P0.10` | 有 NFC 需求时不要占用 |
| RF | 1/5/6 | `ANT_PCB` / `ANT_INT` / `ANT` | - | 跟 RF 方案强绑定 |
| 地 | 2/3/4/7/8/43/44/45/46/53/54/55/56 | `GND` | - | 所有地都要接实心地 |

## 二、建议固定成“所有板共用”的基础接口

这些脚位尽量在所有板上保持同一用途。

| 公共功能 | 模组脚位 | 信号名 | nRF52833 端口 | 推荐理由 |
|---|---:|---|---|---|
| 调试 UART TX | 19 | `GPIO_19` | `P0.03` | EVK 已用作 UART_TX，固件复用方便 |
| 调试 UART RX | 20 | `GPIO_20` | `P0.02` | EVK 已用作 UART_RX |
| UART RTS，可选 | 36 | `GPIO_36` | `P0.16` | EVK 已用作 UART_RTS |
| UART CTS，可选 | 37 | `GPIO_37` | `P0.22` | EVK 已用作 UART_CTS |
| 主 I2C SDA | 14 | `GPIO_14` | `P0.11` | EVK Arduino 兼容映射已使用 |
| 主 I2C SCL | 15 | `GPIO_15` | `P0.12` | EVK Arduino 兼容映射已使用 |
| LED_R | 31 | `GPIO_31` | `P0.27` | EVK 已使用，适合统一 |
| LED_G | 32 | `GPIO_32` | `P0.06` | EVK 已使用 |
| LED_B | 33 | `GPIO_33` | `P0.26` | EVK 已使用 |
| USER_BTN0 | 40 | `GPIO_40` | `P0.15` | EVK SW2 已使用，不与 LED 复用 |

推荐统一网名：

- `ANNA_UART_TX`
- `ANNA_UART_RX`
- `ANNA_UART_RTS`
- `ANNA_UART_CTS`
- `ANNA_I2C_SDA`
- `ANNA_I2C_SCL`
- `ANNA_LED_R`
- `ANNA_LED_G`
- `ANNA_LED_B`
- `ANNA_BTN0`

## 三、推荐作为“母版默认 SPI0”的一组脚

因为 nRF52833 外设复用很灵活，SPI 没有必须绑定的固定脚。这里给一套适合多板复用、又尽量不占掉公共保留脚的建议：

| SPI 功能 | 模组脚位 | 信号名 | nRF52833 端口 | 备注 |
|---|---:|---|---|---|
| SPI0_SCK | 49 | `GPIO_49` | `P0.17` | 普通 GPIO，适合时钟 |
| SPI0_MOSI | 50 | `GPIO_50` | `P0.08` | 普通 GPIO |
| SPI0_MISO | 51 | `GPIO_51` | `P1.01` | 普通 GPIO |
| SPI0_CS0 | 52 | `GPIO_52` | `P0.13` | 普通 GPIO，适合片选 |

推荐统一网名：

- `ANNA_SPI0_SCK`
- `ANNA_SPI0_MOSI`
- `ANNA_SPI0_MISO`
- `ANNA_SPI0_CS0`

如果某块板完全不用 SPI，也建议尽量保留这一组测试点或焊盘命名，方便复用软件。

## 四、推荐作为 ADC / 模拟输入池

优先把模拟量放在这些脚，避免和公共数字接口抢资源。

| 推荐用途 | 模组脚位 | 信号名 | nRF52833 端口 | 备注 |
|---|---:|---|---|---|
| ADC0 | 24 | `GPIO_24` | `P0.05` | 模拟能力脚 |
| ADC1 | 25 | `GPIO_25` | `P0.04` | 模拟能力脚 |
| ADC2 | 27 | `GPIO_27` | `P0.31` | 模拟能力脚，低频优先 |
| ADC3 | 28 | `GPIO_28` | `P0.30` | 模拟能力脚，低频优先 |
| ADC4 | 29 | `GPIO_29` | `P0.29` | 模拟能力脚，低频优先 |
| ADC5 | 30 | `GPIO_30` | `P0.28` | 模拟能力脚，低频优先 |

可额外作为模拟输入候选：

- 19 `GPIO_19 / P0.03`
- 20 `GPIO_20 / P0.02`

但由于这两个脚已经推荐固定给调试 UART，除非某个板型非常特殊，否则不建议动。

## 五、推荐作为低速控制 / 中断 / 片选池

这些脚更适合：

- 按键
- 中断输入
- 片选
- 传感器使能
- 低速状态脚

| 推荐用途 | 模组脚位 | 信号名 | nRF52833 端口 | 备注 |
|---|---:|---|---|---|
| IRQ0 | 38 | `GPIO_38` | `P0.19` | 低频控制优先 |
| IRQ1 | 39 | `GPIO_39` | `P0.23` | 低频控制优先 |
| BTN1 / WAKE | 47 | `GPIO_47` | `P1.07` | 低频控制优先 |
| EN0 / AUX | 13 | `GPIO_13` | `P1.09` | 普通 GPIO，很适合做辅助控制 |
| PWM / AUX | 26 | `GPIO_26` | `P0.21` | 普通 GPIO |
| PWM / AUX | 48 | `GPIO_48` | `P0.07` | 普通 GPIO |

## 六、条件保留脚，不建议默认占用

| 模组脚位 | 信号名 | nRF52833 端口 | 建议 |
|---:|---|---|---|
| 16 | `SWO/GPIO_16` | `P1.00` | 若你重视 trace/debug，就保留给 `SWO`；实在缺脚再复用 |
| 17 | `XL1/GPIO_17` | `P0.00` | 低功耗版本优先保留 |
| 18 | `XL2/GPIO_18` | `P0.01` | 低功耗版本优先保留 |
| 22 | `NFC1/GPIO_22` | `P0.09` | 只有确定不做 NFC 时才改作 GPIO |
| 23 | `NFC2/GPIO_23` | `P0.10` | 只有确定不做 NFC 时才改作 GPIO |
| 34 | `USBDP` | `USBDP` | 只有明确不用 USB 时才不接 |
| 35 | `USBDM` | `USBDM` | 只有明确不用 USB 时才不接 |

## 七、不建议优先拿来跑高速接口的脚

下面这些脚更适合低速或模拟用途，不建议优先拿来放你最依赖的高速时钟或高速总线：

- `GPIO_19 / P0.03`
- `GPIO_20 / P0.02`
- `NFC1 / P0.09`
- `NFC2 / P0.10`
- `GPIO_27 / P0.31`
- `GPIO_28 / P0.30`
- `GPIO_29 / P0.29`
- `GPIO_38 / P0.19`
- `GPIO_39 / P0.23`
- `GPIO_47 / P1.07`

## 八、推荐的“母版分层策略”

### A. 所有板默认一致

- `SWD`
- `RESET_N`
- `UART`
- `I2C`
- `LED_R/G/B`
- `BTN0`
- `SPI0`
- `ADC0~ADC5`

### B. 做成可选位

- `USB`
- `NFC`
- `32.768 kHz crystal`
- `U.FL`
- `板载天线`

### C. 每块子板按需求取舍

- `UART_RTS/CTS`
- 第二按键
- 额外中断脚
- 额外 SPI 片选
- 模拟通道数量

## 九、推荐的统一网名模板

建议你后续所有板都尽量复用这套网名：

- `ANNA_VCC`
- `ANNA_RESET_N`
- `ANNA_SWDCLK`
- `ANNA_SWDIO`
- `ANNA_SWO`
- `ANNA_UART_TX`
- `ANNA_UART_RX`
- `ANNA_UART_RTS`
- `ANNA_UART_CTS`
- `ANNA_I2C_SDA`
- `ANNA_I2C_SCL`
- `ANNA_SPI0_SCK`
- `ANNA_SPI0_MOSI`
- `ANNA_SPI0_MISO`
- `ANNA_SPI0_CS0`
- `ANNA_LED_R`
- `ANNA_LED_G`
- `ANNA_LED_B`
- `ANNA_BTN0`
- `ANNA_IRQ0`
- `ANNA_IRQ1`
- `ANNA_ADC0`
- `ANNA_ADC1`
- `ANNA_ADC2`
- `ANNA_ADC3`
- `ANNA_ADC4`
- `ANNA_ADC5`
- `ANNA_USB_DP`
- `ANNA_USB_DM`
- `ANNA_VBUS`
- `ANNA_NFC1`
- `ANNA_NFC2`

## 十、推荐你真的长期坚持的规则

- 一旦定了公共 pin map，就不要因为某一块板“刚好方便”而随手改
- 如果某个子板必须改 pin map，就让它成为显式特例，不要悄悄兼容
- 软件仓库里同步维护一份和这里一致的 board pin header / dts overlay
- 原理图页里同时写：
  `模组 pad 编号`
  `ANNA GPIO 名称`
  `nRF52833 P0.x / P1.x`
  `你自己的公共网名`

## 参考来源

- [README.md](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/README.md)
- [docs/ANNA-B402_DataSheet_UBX-20032372.pdf](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/docs/ANNA-B402_DataSheet_UBX-20032372.pdf)
- [docs/ANNA-B4_System_Integration_Manual_UBX-21000517.pdf](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/docs/ANNA-B4_System_Integration_Manual_UBX-21000517.pdf)
- u-blox OpenCPU EVK-ANNA-B4 board support and EVK pin mapping
