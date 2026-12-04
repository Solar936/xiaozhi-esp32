# 星火 ESP32-S3 Mini 引脚分配（含外接打印头）

板卡：ESP32-S3R8（封装内 8MB 八线 PSRAM）+ 外置 16MB SPI Flash，板载 LED、EN/RESET 键、BOOT(GPIO0) 键。
原理图：`D:\AI_Work\02_DIY\esp32s3_mini\ESP32-S..v1.pdf`（第 1 页为全部电路，第 2 页为空白 BOM 页）。
固件 board 目录：`main/boards/xinghuo-s3-mini/`。

## 1. 排针引出（2 个 2×11，共 37 个 GPIO）

左排针：

| 序号 | 左列 | 右列 | 序号 | 左列 | 右列 |
|---|---|---|---|---|---|
| 1 | GPIO0 | EN | 7 | GPIO17 | GPIO18 |
| 2 | GPIO7 | GPIO8 | 8 | GPIO21 | GPIO26 |
| 3 | GPIO9 | GPIO10 | 9 | 3V3 | 3V3 |
| 4 | GPIO11 | GPIO12 | 10 | GND | GND |
| 5 | GPIO13 | GPIO14 | 11 | VIN | VIN |
| 6 | GPIO15 | GPIO16 | | | |

右排针：

| 序号 | 左列 | 右列 | 序号 | 左列 | 右列 |
|---|---|---|---|---|---|
| 1 | GPIO1 | GPIO3 | 7 | GPIO39 | GPIO40 |
| 2 | GPIO4 | GPIO2 | 8 | GPIO36 | GPIO38 |
| 3 | GPIO6 | GPIO5 | 9 | GPIO35 | GPIO37 |
| 4 | GPIO43_TXD0 | GPIO45 | 10 | GPIO33 | GPIO34 |
| 5 | GPIO44_RXD0 | GPIO42 | 11 | GPIO48 | GPIO47 |
| 6 | GPIO46 | GPIO41 | | | |

## 2. 引出了但不能用的脚

依据 `esp-idf-v6.1/components/esp_hal_gpspi/esp32s3/include/soc/spi_pins.h` 与 `components/esp_psram/esp_psram_impl_octal.c`：

| GPIO | 实际用途 | 结论 |
|---|---|---|
| 26 | `MSPI_IOMUX_PIN_NUM_CS1`，八线 PSRAM 片选（`esp_gpio_reserve` 保留） | 不可用 |
| 27–32 | Flash（CS0/CLK/MISO/MOSI/HD/WP） | 未引出 |
| 33 / 34 / 35 / 36 / 37 | 八线 PSRAM D4 / D5 / D6 / D7 / DQS | 不可用 |
| 19 / 20 | USB D- / D+ | 未引出 |
| 45 | strap（VDD_SPI 电压选择） | 不建议用 |
| 46 | strap，且仅输入 | 不建议用 |
| 0 | 板载 BOOT 按键 | 可用，但作为按键占用 |
| 48 | 板载 LED（GPIO48→1K→LED_R） | 可用，但作为状态灯占用 |

## 3. 当前固件已占用（12 根）

| 功能 | 引脚 |
|---|---|
| ST7789 CLK / DATA / CS / DC / RST / BL | 4 / 5 / 6 / 7 / 8 / 9 |
| INMP441 SCK / WS / SD | 10 / 11 / 12 |
| MAX98357 BCLK / LRC / DIN | 13 / 14 / 15 |
| 板载 LED / BOOT 键 | 48 / 0 |

## 4. 外接打印头方案（e-printer）

e-printer（`D:\AI_Work\01_Code\workspace2_esp_idf\e-printer`）实际用量：打印头本体 5 根 + 走纸电机 5 根 + 升压波形 1 根 = 11 根必需，加纸张检测共 12 根。

| 功能 | e-printer 默认脚 | 本板建议脚 | 备注 |
|---|---|---|---|
| 打印头 MOSI | 16 | 16 | 硬件 SPI，最大 5MHz |
| 打印头 CLK | 17 | 17 | |
| 打印头 LATCH | 18 | 18 | |
| 打印头 STB1 | 48 | 21 | 低有效，STB1/STB2 不可同时使能 |
| 打印头 STB2 | 21 | 47 | |
| 电机 AIN1（DRV8833） | 4 | 39 | JTAG 脚，不用 JTAG 即可 |
| 电机 AIN2 | 5 | 40 | |
| 电机 BIN1 | 6 | 41 | |
| 电机 BIN2 | 7 | 42 | |
| 电机 SLEEP | 47 | 43 | UART0 TXD，console 在 USB 上，可用 |
| 升压 1kHz 方波 | 38 | 38 | `powerCtrl.c`，默认 38 |
| 纸张检测 ADC | ADC1_CH1（代码写死） | 2 | 必须用 ADC1（GPIO1–10） |

分配后剩余：`1`、`3`、`44`（`3` 为 strap，尽量别动）。

## 5. 移植到本板时必须改的代码

1. `components/myPeripheral/printer.c`：3 处 `SPI3_HOST` 改 `SPI2_HOST`（SPI3 已被 ST7789 占用）。
2. `main/Kconfig.projbuild`、`sdkconfig`：把 `PRINTER_*`、`DRV8833_*`、`SENSOR_PAPER_PIN` 改成上表建议值。
3. 纸张检测：`sensor.c` 写死 `ADC_CHANNEL_1`（S3 上 = GPIO2），`CONFIG_SENSOR_PAPER_PIN` 实际未被引用；要换脚需改代码。
4. 机芯加热电源 VH 需独立升压（GPIO38 只提供 1kHz 驱动信号），不要从 3V3 直供加热头。
