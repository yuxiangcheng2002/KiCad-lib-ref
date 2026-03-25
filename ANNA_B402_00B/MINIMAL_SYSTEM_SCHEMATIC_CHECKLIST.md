# ANNA-B402 最小系统原理图检查清单

这份清单面向“每次新开一块 ANNA-B402 板之前都先过一遍”的用途。

## 0. 先做 4 个架构决定

- [ ] 这块板是 `ANNA-B402` 专用板，还是要兼容 `ANNA-B1` 旧脚位思路
- [ ] RF 方案已选定：
  `板载天线 corner`
  `板载天线 edge`
  `外置天线 U.FL`
- [ ] 是否使用 `USB`
- [ ] 是否使用 `NFC`
- [ ] 是否安装 `32.768 kHz` 低功耗晶体

如果这 5 个问题没先定，后面的原理图和布局很容易反复改。

## 1. 模组与封装

- [ ] 原理图符号使用的是 [2026-02-04_14-19-17.kicad_sym](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/2026-02-04_14-19-17.kicad_sym)
- [ ] PCB 封装使用的是 [footprints.pretty/ANNA-B402_UBL.kicad_mod](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/footprints.pretty/ANNA-B402_UBL.kicad_mod)
- [ ] Pin 1 方向和封装丝印方向已核对
- [ ] 中央裸露焊盘 `53/54/55/56` 明确接地
- [ ] 所有 `GND` 焊盘都接到实心地平面，不遗漏
- [ ] 没有把任何保留脚或不确定脚误接到外设

## 2. 电源

- [ ] `VCC` 供电范围明确满足 `1.7 V ~ 3.6 V`
- [ ] 如果用 USB，`VBUS` 明确由 `5 V` 提供
- [ ] 电源入口已决定使用 `LDO` 还是 `SMPS`
- [ ] 如果使用 `SMPS`，已评估开关纹波和布局噪声对 RF 的影响
- [ ] 模组 `VCC` 附近已放本地去耦
- [ ] 同时考虑了高频去耦和较大容量储能，不只放一个电容
- [ ] 电源地回流路径短，不穿越 RF 敏感区
- [ ] 供电能覆盖发射峰值电流，不只是平均电流
- [ ] 若整板可能遭受异常上电或 EOS，已考虑过流保护

说明：
- 官方在系统集成手册中没有要求固定只能用某一种稳压器，而是建议按输入电压、效率、热设计来选。
- 真正关键的是 `VCC` 干净、地好、回流短、不要把开关噪声带进 RF 区。

## 3. 调试、下载、恢复

- [ ] `SWDCLK` 已引出
- [ ] `SWDIO` 已引出
- [ ] `GND` 已在调试接口附近提供参考
- [ ] `Vref/VDD_IO` 已在调试接口附近提供参考
- [ ] 预留了 `10-pin Cortex Debug`、Tag-Connect 或最少测试点
- [ ] `RESET_N` 已预留测试点
- [ ] 如需现场调试，已决定是否保留 `SWO/GPIO_16`

强烈建议：
- 不管板子多小，都至少留 `SWDIO`、`SWDCLK`、`RESET_N`、`GND`、`Vref` 测试点。
- 量产、救砖、固件 bring-up 阶段，没有 SWD 会非常被动。

## 4. 复位与启动状态

- [ ] `RESET_N` 没有被外部电路错误拉低
- [ ] `RESET_N` 上电时电平定义明确，不悬空
- [ ] 所有关键控制脚在上电瞬间都有确定状态
- [ ] 使用弱上拉/下拉的高阻网络时，已经检查串扰风险

## 5. 低功耗时钟

- [ ] 已明确决定使用内部 LFCLK 还是外部 `32.768 kHz`
- [ ] 如果要最低待机功耗，已优先考虑外部晶体
- [ ] 如果兼容某些第三方协议栈，已确认是否要求外部晶体
- [ ] 若使用外部晶体，`XL1/GPIO_17` 与 `XL2/GPIO_18` 只服务于该晶体网络
- [ ] 若不使用外部晶体，已按官方建议处理 `XL1/XL2`
- [ ] 已给 `XL1/XL2` 预留可选焊盘，方便同一母版做高低配

EVK 参考值：
- `32.768 kHz`
- `20 ppm`
- 负载电容示例 `22 pF`

## 6. USB，可选

- [ ] 只有在这块板确实需要 USB 时，才占用 `VBUS`、`USBDP`、`USBDM`
- [ ] `VBUS` 确实来自 `5 V`
- [ ] `USBDP/USBDM` 作为差分对处理
- [ ] 已预留 USB ESD 保护
- [ ] 已检查是否为 `ANNA-B1/ANNA-B4` 共板设计
- [ ] 如果是共板设计，已再次确认 `USBDP/USBDM` 不会被历史兼容逻辑绑到 GND

注意：
- 对 `ANNA-B402` 专用板，优先按 `ANNA-B4` 原生参考设计处理 USB。
- 对兼容 `ANNA-B1` 的共板，USB 需要单独复查，不要直接套。

## 7. NFC，可选

- [ ] 若使用 NFC，`NFC1` 与 `NFC2` 以差分方式连接天线
- [ ] 若不使用 NFC，但要当 GPIO，用途和软件配置已写清楚
- [ ] 没有出现“硬件接了 NFC 天线、软件却把该脚当普通 GPIO”的情况
- [ ] NFC 天线和 2.4 GHz 天线物理距离已评估

## 8. RF 与天线

- [ ] 已明确选用 `板载天线` 或 `外置天线`
- [ ] 板载天线版本直接参考 [docs/ANNA-B4_System_Integration_Manual_UBX-21000517.pdf](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/docs/ANNA-B4_System_Integration_Manual_UBX-21000517.pdf) 附录 B
- [ ] 外置天线版本 RF 走线按 `50 ohm` 设计
- [ ] 外置天线版本已预留 `Pi` 匹配网络
- [ ] RF 走线尽可能短
- [ ] 天线净空区没有在任何层乱走线
- [ ] RF 走线周围与地和其他线保持足够间距
- [ ] 天线附近没有金属件、电池、屏蔽罩边缘、FPC、大地铜突入
- [ ] 如使用金属外壳，已优先考虑外置天线

RF 参考规则：
- 阻抗目标 `50 ohm`
- 频段 `2400 - 2500 MHz`
- 官方推荐回波损耗 `S11 < -10 dB`
- 同层 `trace-to-ground clearance` 建议至少为线宽的 `2x`

## 9. 常用外设接口

- [ ] 已预留一组稳定的 `UART` 作为 log / factory / recovery 接口
- [ ] 已预留一组稳定的 `I2C` 作为传感器主总线
- [ ] 如果多个板会复用同一固件框架，SPI/UART/I2C 的网名已经统一
- [ ] 所有外设中断脚、使能脚、片选脚在上电瞬间电平安全
- [ ] 模拟输入优先放在模拟能力更好的 GPIO 上

## 10. 布局前最后一轮检查

- [ ] 模组放置位置先于整板布线决定，不是最后塞进去
- [ ] RF 区和数字噪声区分区明确
- [ ] DC/DC、电感、高速时钟源不靠近天线
- [ ] 主地平面连续，没有在模组关键区域下方被切裂
- [ ] 所有关键测试点都留有探针落点空间
- [ ] 若做多板共用，已确认这块板没有私自改掉公共 pin map

## 11. 首板 bring-up 建议必须预留

- [ ] `SWDIO`
- [ ] `SWDCLK`
- [ ] `RESET_N`
- [ ] `GND`
- [ ] `VCC` 测点
- [ ] 一组 `UART TX/RX`
- [ ] 至少 1 个 LED
- [ ] 至少 1 个按键或独立控制输入

## 12. 最小系统推荐保留项

如果你要做多块板共用母版，建议默认都保留：

- [ ] `SWD`
- [ ] `RESET_N`
- [ ] 一组 `UART`
- [ ] 一组 `I2C`
- [ ] `XL1/XL2` 可选位
- [ ] `USB` 可选位
- [ ] `NFC` 可选位
- [ ] `U.FL` 或官方板载天线之一

## 13. 官方参考文件

- 数据手册: [docs/ANNA-B402_DataSheet_UBX-20032372.pdf](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/docs/ANNA-B402_DataSheet_UBX-20032372.pdf)
- 系统集成手册: [docs/ANNA-B4_System_Integration_Manual_UBX-21000517.pdf](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/docs/ANNA-B4_System_Integration_Manual_UBX-21000517.pdf)
- EVK 用户指南: [docs/EVK-ANNA-B4_UserGuide_UBX-21008123.pdf](/Users/yuxiangjasoncheng/Desktop/KiCad-lib-ref/ANNA_B402_00B/docs/EVK-ANNA-B4_UserGuide_UBX-21008123.pdf)
