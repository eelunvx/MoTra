# MoTra 硬件项目

MoTra 硬件项目的统一工程仓库，按板卡整理 IR-RING、MotraCAM 和 MotraHub 的设计文件、制造输出与审核记录。

## 板卡总览

| 目录 | 板卡 | 当前版本 / 状态 | 主要规格 | 入口文档 |
| --- | --- | --- | --- | --- |
| [`IR-RING/`](IR-RING/) | IR-RING 红外频闪灯环 | V1.1 M6 封板候选，DRC 0/0/0；BOM 44/44 LCSC 与下单工艺已闭环（2027-01-02） | 55×55 mm，2 层 1.6 mm，850 nm 红外灯环，中心孔 Ø18 mm | [`IR-RING/README.md`](IR-RING/README.md) |
| [`MotraCAM/`](MotraCAM/) | MotraCAM-CARRIER 相机载板 | **V1.3 首版验证板制造发布版**（基于 `654419a`；2027-01-02 电源保护/DNP 整改，DRC 0/0/0） | 90×90 mm，4 层，RP/EDATEC CM0 相机 + USB-C + RS-422 + microSD + 20V/5V | [`MotraCAM/README.md`](MotraCAM/README.md) |
| [`MotraHub/`](MotraHub/) | MotraHub-8PORT 八口 Hub 板 | **V5.1 全连接封板与制造发布版**（DRC 0/0/0；2027-01-02 端口限流 `24k/0.50A` 与 J3 `DB2ERC-5.08-2P-BK` 整改）；V5.0 为上一版基线，V4.4/V4.5 历史基线保留 | 8 路相机接口，20 V 单电源输入，CH32V307 控制 | [`MotraHub/V5.1/README.md`](MotraHub/V5.1/README.md) |
| [`interconnect/`](interconnect/) | 跨板接口与核算文档 | 随板卡版本维护 | 相机-灯板功率/串数核算、Hub-相机 ICD、灯板与相机板评审批注 | [`interconnect/README.md`](interconnect/README.md) |

## 目录说明

- `IR-RING/`：来自 IR-RING V1.1 灯板工程，包含 KiCad 10 原理图/PCB、M6 制造包（Gerber/钻孔/CPL/BOM）、审核报告与 3D 渲染。
- `MotraCAM/`：来自 MotraCAM-CARRIER V1.3 工程，当前正式工程在 `kicad/V1.3/`，首版验证板制造包在 `manufacturing/V13_final/`；V1.2 审核包保留在 `output/review_v12_routed/`（不投板）。
- `MotraHub/`：来自 MotraHub-8PORT 工程，当前定稿 **V5.1** 位于 `MotraHub/V5.1/`（KiCad 工程、`manufacturing/V51_final/` 制造包、渲染图与报告）；V5.0 为上一版基线，V4.4/V4.5 历史基线保留在 `MotraHub/` 根目录。
- `interconnect/`：从 AsterTrack 项目归档的跨板接口与核算文档，供三块板卡联合设计时查阅。

各板卡目录内保留原有 README、CHANGELOG、脚本和制造文件；临时工作目录 `work/` 未纳入仓库。

## 版本来源

- 灯板：`IR-RING V1.1`（M6 封板候选，2027-01-01；2027-01-02 完成 BOM 44/44 LCSC 补齐与下单工艺固化，投单归档包 `IR-RING/V1.1/outputs/IR-RING-V1.1-投单包-20270102.zip`）
- 相机板：MotraCAM-CARRIER V1.3（基线 `motracam-v1.3-relayout90` `654419a`；2027-01-02 电源保护/DNP 整改并重导首版验证板打样制造包 `MotraCAM/manufacturing/V13_final/`）
- Hub 板：**MotraHub-8PORT V5.1 全连接封板与制造发布版**（`MotraHub/V5.1/`，2027-01-01；2027-01-02 端口限流/J3 整改，DRC 0/0/0）；历史基线 V4.4 place22 / V4.5 place26 保留在 `MotraHub/` 根目录（来源 `eelunvx/MotraHub-8PORT-V4.4` `main` `1225895`）
