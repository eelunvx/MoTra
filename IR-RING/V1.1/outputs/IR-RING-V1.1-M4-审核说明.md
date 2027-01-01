# IR-RING V1.1 — M4 手工整改审核说明（2026-12-31）

## 结论：部分关闭，暂不建议直接发板

本次 M4 完成了 SW_A / SW_B 两条高频开关网络的加粗与 SW_B 零换层过孔整改，保持了 DRC 0 违规 / 0 未连接 / 0 一致性差异；丝印、Gerber job、最终 Gerber/钻孔/CPL、装配 BOM/CPL 切分和 3D 渲染均已按最终板重新生成。但复核意见中的 20V_IR、20V_FUSED、V_LIMITED 主干加粗与 LDO_FB 缩短尚未达到 P0/P1 门槛，**不能按“可发板”状态签核**。

## 已完成并验证（DRC 0 / 0 / 0）

- **SW_A**：0.15 mm 段已清零；B.Cu 1.0 mm 主干 + 0.65 mm 窄颈 + 0.25 mm TP 支路，0 过孔。
- **SW_B**：0.15 mm 段已清零、4 个换层过孔已消除；B.Cu 1.0 mm 主干 + 0.5 mm 窄颈，0 过孔。
- **U2 地岛修复**：SW_B 北移后打开走廊，B.Cu 0.30 mm IGND 连接 + (-20.75,-2.80) 缝合过孔，恢复 U2 局部铺铜与主 IGND 连通，消除原 fill-fill 未连接。
- **连带重布**：CSN_B、COMP_B、LED_B_K、V_LIMITED 支路及 IGND 清理完成，DRC 保持 0/0/0。
- **丝印**：F.Silkscreen 已加 `IR-RING V1.1`、`REV V1.1 2026-12`、`850nm IR - AVOID DIRECT EYE EXPOSURE`、`J1: 1=20V 2=GND 3=STROBE 4=EN_DBG`。
- **Gerber job**：Revision=`V1.1`，Finish=`HAL lead-free`（对应 LF-HASL；下单时仍需在板厂页面显式确认阻焊颜色/表面处理）。
- **制造文件**：最终板重新导出 Gerber、PTH/NPTH、CPL；装配切分校验 87 SMT 行（背面 79 / 正面 8）、J1 THT 单独 1 行，BOM/CPL 位号零差异。

## 尚未关闭项（如实列出）

| 项目 | 复核门槛 | 当前实测 | 状态 |
|---|---|---|---|
| 20V_IR | 主干 ≥0.6–0.8 mm | 42.80 mm 中 38.36 mm（89.6%）仍 0.15 mm | 未关闭 |
| 20V_FUSED | 主干 ≥0.6–0.8 mm | 63.60 mm 中 57.24 mm（90.0%）仍 0.15 mm | 未关闭 |
| V_LIMITED | 主干 ≥0.8–1.0 mm | 187.73 mm 中 116.92 mm（62.3%）仍 0.15 mm，7 过孔 | 未关闭 |
| LDO_FB | <5 mm、0 过孔 | 52.66 mm、4 过孔；R_LDO1/R_LDO2 未搬迁 | 未关闭 |
| BOM LCSC | 补齐料号并核对关键型号 | LCSC 列仍为空；SFH 4715AS A01 / TPS922055 待采购核对 | 待补 |
| 外部 4 项确认 | 线束/逻辑/净空/封装 | CAM-CARRIER J4、LT-9281、堆叠 ≥14 mm、TPS922055DMT 封装 | 待确认 |

说明：20V_IR / 20V_FUSED 的顶层走线走廊被 UVLO_FD、OVP_FD、SHDN_FD 等多条 0.15 mm 信号线夹住，直接加粗会产生大量短路/间距违规；U4 周围的 1V8_IR、DGND、IGND 细线环也占满了 R_LDO1/R_LDO2 的就近落点。这两项需要连同周边信号一起做区域拆线重布，不能靠单网改宽干净收敛。本轮未用违规走线冒充完成。

## 变更文件

- 板：`kicad/IR-RING-V1.1.kicad_pcb`（最终候选）、`kicad/IR-RING-V1.1.kicad_pro`
- DRC：`outputs/IR-RING-V1.1-M4-DRC.json`
- 审计：`outputs/IR-RING-V1.1-M4-audit.json`
- 制造包：`outputs/manufacturing/gerber/*`、`outputs/manufacturing/drill/*`、`outputs/manufacturing/*BOM*`、`outputs/manufacturing/*CPL*`
- 3D 渲染：`outputs/IR-RING-V1.1-M4-3D-top.png`、`outputs/IR-RING-V1.1-M4-3D-bottom.png`
