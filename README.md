# ZMY-Project-v1-new

校赛巡检小车项目，STM32F1 主控 + TB6612FNG 电机驱动。

## 团队分工

- **A（硬件与安全）**：电源、电机驱动、接线与安全上电
- **B（控制与固件）**：STM32CubeMX 工程、GPIO/PWM/UART 控制
- **C（数据与材料）**：仓库管理、CSV 数据解析、测试记录模板

## 目录结构

| 目录 | 说明 |
|------|------|
| docs/ | 接口协议、引脚表、联调记录 |
| data/ | 串口采集的 CSV 测试数据 |
| scripts/ | Python 数据处理脚本 |
| templates/ | 测试记录、问题单模板 |
| firmware/ | STM32 固件工程 |
| hardware/ | BOM 表、接线图 |

## 串口协议

- 波特率：115200
- 数据格式：`timestamp,left_pwm,right_pwm,voltage`
- 详见 [docs/protocol.md](docs/protocol.md)

## 环境依赖

- Python 3.x（`pip install pandas matplotlib`）
- STM32CubeMX / Keil MDK
