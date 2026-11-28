# ❤️ STM32 MAX30102 心率血氧手环（OLED + 跌倒报警）

**STM32 MAX30102 Heart-Rate & SpO2 Wristband with Fall Alarm**

![MCU](https://img.shields.io/badge/MCU-STM32F103-blue)
![Sensor](https://img.shields.io/badge/Sensor-MAX30102-red)
![Display](https://img.shields.io/badge/Display-OLED%200.96%22-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

基于 STM32 的可穿戴健康监测手环：MAX30102 采集心率与血氧，DS18B20 测体温，ADXL345 计步并检测跌倒/倾斜，DS1302 提供 RTC，OLED 显示数据，超限时蜂鸣器报警，串口按固定协议输出给上位机。

![原理图](media/schematic.png)

## 功能

- **心率 / 血氧**：MAX30102，移动平均 + 阈值判断
- **体温**：DS18B20，0.1 °C 分辨率
- **计步**：ADXL345 三轴加速度，步数掉电保存
- **跌倒 / 倾斜检测**：ADXL345 自由落体与倾斜标志，超时后串口输出 `fall`
- **RTC**：DS1302 显示年月日时分秒
- **报警**：心率/血氧/体温超出设定范围时蜂鸣器间歇鸣叫，OLED 闪烁
- **阈值设置**：按键进入设置菜单，参数写入 STM32 内部 Flash
- **串口协议**：`$Heartrate:xx#,$Spo2:xx#,$Temperature:xx.x#`

## 硬件清单

| 器件 | 型号 | 数量 | 说明 |
|---|---|---|---|
| 主控 | STM32F103C8T6 | 1 | 72 MHz |
| 心率血氧 | MAX30102 | 1 | I²C，地址 0xAE |
| 加速度 | ADXL345 | 1 | I²C，计步/跌倒 |
| 温度 | DS18B20 | 1 | 单总线 |
| RTC | DS1302 | 1 | 三线接口 |
| 显示 | 0.96" OLED SSD1306 | 1 | I²C 0x78 |
| 蜂鸣器 | 有源蜂鸣器 | 1 | PB9 |
| 按键 | 轻触开关 | 5 | 设置/加减/确认 |
| 电源 | 3.3 V 锂电池 + 充电管理 | 1 | 参考原理图 |

> BOM 见 [`hardware/BOM.xlsx`](hardware/BOM.xlsx)，原理图见 [`hardware/原理图.pdf`](hardware/原理图.pdf)。

## 接线表

| 模块 | 信号 | STM32 引脚 |
|---|---|---|
| OLED | SCL / SDA | PB6 / PB7 |
| MAX30102 + ADXL345 | SCL / SDA | PB11 / PB10（软件 I²C） |
| DS18B20 | DQ | PA11 |
| DS1302 | CE / DAT / SCLK | PC15 / PC14 / PC13 |
| 蜂鸣器 | BEEP | PB9 |
| 按键 | KEY0–KEY3 | PB12 / PB13 / PB14 / PB15 |
| 按键 | KEY4 | PA8 |
| 串口 | TX / RX | PA9 / PA10 |

> **引脚冲突提示**：源码 `led.h` 把 LED 定义在 **PC13**，与 DS1302 的 SCLK（PC13）冲突。实际硬件不要同时接 LED 和 DS1302，或把 `led.h` 改到其他空闲引脚。

## 串口协议

| 字段 | 格式 | 示例 |
|---|---|---|
| 心率 | `$Heartrate:%d#` | `$Heartrate:72#` |
| 血氧 | `$Spo2:%d#` | `$Spo2:98#` |
| 体温 | `$Temperature:%.1f#` | `$Temperature:36.5#` |
| 跌倒 | `fall` | `fall` |
| 阈值回传 | `$setHeartMin:%d#` 等 | `$setHeartMin:60#` |

默认阈值：心率 60–120，体温 15.0–37.3 °C，血氧下限见源码。

## 编译与烧录

1. Keil MDK 5 打开 `firmware/Project/RVMDK(uV4)/HelTec.uvprojx`。
2. 选择 STM32F103C8，编译。
3. ST-Link 烧录；也可直接使用 `firmware/prebuilt/firmware.hex`。
4. 串口 115200 8N1 可查看心率/血氧/体温输出。

## 目录结构

```
stm32-max30102-oximeter/
├── firmware/
│   ├── User/           # main、MAX30102、ADXL345、OLED、DS1302、DS18B20
│   ├── Libraries/      # CMSIS + 标准外设库
│   ├── Project/        # Keil 工程
│   ├── Doc/            # 原工程说明
│   └── prebuilt/       # 预编译 HEX
├── hardware/
│   ├── 原理图.pdf
│   └── BOM.xlsx
└── media/schematic.png
```

## 常见问题

- **心率一直为 0**：手指需覆盖 MAX30102 传感器窗口，环境光过强时遮挡。
- **血氧跳动大**：保持静止，等待算法平均；检查 LED 电流配置。
- **跌倒误报**：调整 ADXL345 的 `THRESH_FF`、`TIME_FF` 与 `fallTime`。
- **OLED 不亮**：确认 PB6/PB7 与 0x78 地址。
- **无法保存阈值**：检查 `stmflash.c` 的写入地址是否与程序区冲突。

## English Summary

A wearable STM32 health band using MAX30102 for heart rate/SpO₂, DS18B20 for temperature, ADXL345 for step counting and fall detection, DS1302 RTC, OLED display and buzzer alarm. Thresholds are configurable via keys and stored in internal flash; data is streamed over UART with a simple `$...$` protocol.

## 致谢

工程基于常见 MAX30102/ADXL345 课程套件与开源例程修改，原理图与 BOM 来自套件资料。第三方代码与资料版权归原作者。

## License

MIT License，版权归 段睿（DR20061116）所有；第三方模板与库保留其原始许可。
