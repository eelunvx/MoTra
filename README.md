# MoTra 硬件项目

MoTra 动作捕捉硬件项目的统一工程仓库，按板卡整理灯板、相机板和 Hub 板的设计文件、制造输出与审核记录。

## 板卡总览

| 目录 | 板卡 | 当前版本 / 状态 | 主要规格 | 入口文档 |
| --- | --- | --- | --- | --- |
| [`lamp-board/`](lamp-board/) | IR-RING 红外频闪灯环 | V1.1 M6 封板候选，DRC 0/0/0 | 55×55 mm，2 层 1.6 mm，850 nm 红外灯环，中心孔 Ø18 mm | [`lamp-board/README.md`](lamp-board/README.md) |
| [`camera-board/`](camera-board/) | MotraCAM-CARRIER 相机载板 | V1.2，routed_polish 终审通过 | 90×80 mm，4 层，RP/EDATEC CM0 相机 + USB-C + RS-422 + microSD + 20V/5V | [`camera-board/README.md`](camera-board/README.md) |
| [`hub-board/`](hub-board/) | MotraHub-8PORT 八口 Hub 板 | V4.5（place26）工程候选包 | 8 路相机接口，20 V 单电源输入，CH32V307 控制 | [`hub-board/README.md`](hub-board/README.md) |
| [`interconnect/`](interconnect/) | 跨板接口与核算文档 | 随板卡版本维护 | 相机-灯板功率/串数核算、Hub-相机 ICD、灯板与相机板评审批注 | [`interconnect/README.md`](interconnect/README.md) |

## 目录说明

- `lamp-board/`：来自 IR-RING V1.1 灯板工程，包含 KiCad 10 原理图/PCB、M6 制造包（Gerber/钻孔/CPL/BOM）、审核报告与 3D 渲染。
- `camera-board/`：来自 MotraCAM-CARRIER V1.2 工程，包含 `kicad/`、`output/`、`docs/`、`reference/`、`scripts/` 与设计说明。
- `hub-board/`：来自 MotraHub-8PORT 工程，包含 V4.4/V4.5 的 KiCad 工程、制造输出、审核文档与发布包。
- `interconnect/`：从 AsterTrack 项目归档的跨板接口与核算文档，供三块板卡联合设计时查阅。

各板卡目录内保留原有 README、CHANGELOG、脚本和制造文件；临时工作目录 `work/` 未纳入仓库。

## 版本来源

- 灯板：`IR-RING V1.1`（M6 封板候选，2027-01-01）
- 相机板：`eelunvx/MotraCAM-CARRIER-V1.2` `main`（`55f66a6`）
- Hub 板：`eelunvx/MotraHub-8PORT-V4.4` `main`（`1225895`，含 V4.5 place26 工程候选）
