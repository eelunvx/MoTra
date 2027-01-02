# MotraCAM-CARRIER-V1.3

MotraCAM 相机载板（90 × 90 mm，4 层，RP/EDATEC CM0 相机 + USB-C + RS-422 + microSD + 20V/5V 电源链路）。

**状态：V1.3 首版验证板制造发布版**。已完成独立全量核验，准予进入首版验证板打样；DRC **0 violations / 0 unconnected / 0 schematic_parity**。对应分支 `motracam-v1.3-relayout90` 提交 `654419a`，正式工程位于 `kicad/V1.3/`，制造包位于 `manufacturing/V13_final/`。

## 最终指标（654419a）

- 板框 90 × 90 mm，4 层 1.6 mm FR4，外层 1 oz / 内层 0.5 oz，表面处理 **ENIG**；142 个封装全部 F.Cu（单面贴装）。
- 走线 **3349 段**（F.Cu 2056 / B.Cu 1208 / In2.Cu 85），过孔 **512 个**（0.60/0.30 × 500、0.50/0.30 × 7、0.70/0.35 × 3、0.80/0.40 × 2），最小线宽 0.15 mm。
- 内层：In1.Cu 为 1 个完整 GND 轮廓、0 条信号走线；In2.Cu 的 85 段走线全部为直流/低速线，5V_CM0 为 1 个完整轮廓，5V_BUCK 为 2 个轮廓（约 519.4 mm²，无孤立碎铜、连通性为 0，独立核验已接受）。
- 关键模拟反馈 COMP_BUCK / COMP_RC：4.515 / 1.797 mm、全程 F.Cu、0 过孔。
- PCB SHA-256：`f6164254fc8a17239e5c0df4b04ae5d9ff28539c5e0d6bcb592cd1d8802292d0`。

## SI/PI 与独立核验结果

| 项目 | 结果 |
|---|---|
| CSI 6 线（CK / D0 / D1） | 全部 23.625 mm、F.Cu、0 过孔、0.000 mm 偏斜 |
| USB_DP / DN | 26.524 / 26.397 mm、F.Cu、0 过孔、0.127 mm 偏斜 |
| SDIO 6 线 | 全部 F.Cu、0 过孔、41.772–46.536 mm，最大偏斜 4.764 mm ≤ 5 mm |
| CAM RS-422 TX 总长 | 42.333 / 41.307 mm（1 / 4 孔） |
| CAM RS-422 RX 总长 | 32.888 / 32.209 mm（2 / 2 孔；CAM_RX_N 10.90 mm 在 In2.Cu） |
| 功率线宽 | PORT_VCC_RAW/FUSED、20V_PROTECTED、20V_IR、SW_BUCK 以 0.25 mm 为主；首板实测满载温升，V1.4 评估加宽至 0.5–0.8 mm |

## 制造包

目录：`manufacturing/V13_final/`

- `Gerber/`：11 层 Gerber + job 文件（ENIG，1.6 mm，4 层）。
- `Drill/`：PTH 535 孔 / NPTH 8 孔拆分文件、孔位图与钻孔报告（PTH/NPTH 文件头分别为 `Plated` / `NonPlated`）。
- `BOM_grouped.csv`：96 行 / 103 颗；`BOM_components.csv`：142 个板级封装明细；`CPL_TOP.csv`：103 行（与 BOM 逐位号/值/封装一致）；`CPL_BOTTOM.csv`：仅表头。
- `Assembly.pdf`、`DRC_final.json`、顶面渲染图、`README.md`、`交付说明与最终报告.md`、`MANIFEST-SHA256.txt`、`MotraCAM-CARRIER-V1.3_制造包.zip`。

> 下单和贴装只使用 `manufacturing/V13_final/`；不要混用 `output/review_v12_routed/` 的旧版 V1.2 制造文件。

## 下单/联调前仍需确认

1. **J1（1.00 mm FPC15 上接/下接）** 与 **J6（CTRL5 实物针序/连接器型号）**：当前仍为 `*_PENDING` 封装，下单前必须按实物确认。
2. **`piCore-16.0.0` 下 `bcm2835-unicam.ko` 采集验证**：并行推进，不阻塞首版打样。
3. **首板联调**：CAM RS-422 实测 8 MBaud / 5 m 误码率；满载实测 U1/L1/D3、20V_PROTECTED、SW_BUCK 温升。
4. **阻抗与 DFM**：USB 90 Ω、RS-422/CSI 100 Ω 为设计目标，未做板厂阻抗条实测；板厂 DFM 与首板电气实测保持 OPEN。

## 仓库内容

- `kicad/V1.3/`：当前正式 KiCad 10 工程（`MotraCAM-CARRIER-V1.3.kicad_pcb` / `.kicad_pro` / 分层原理图）。
- `kicad/V1.2/`：V1.2 历史工程（90 × 80 mm，仅存档）。
- `manufacturing/V13_final/`：V1.3 正式制造交付包。
- `output/review_v12_routed/`：V1.2 历史审核包，不用于投板。
- `docs/`、`lib/`、`scripts/`、`reference/`：设计文档、符号/封装库、过程脚本与参考资料。

## 许可与使用

自有硬件设计，未声明开源许可；如需引用请联系仓库所有者。参考的第三方数据手册与开源封装/符号库遵循各自原始许可。
