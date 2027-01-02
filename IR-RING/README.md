# IR-RING — 850nm 红外频闪灯环

## 当前版本

**V1.1 M6 封板候选包（2027-01-01）已完成，投单前 BOM/工艺闭环（2027-01-02）已完成：** KiCad 10 原理图 + 2 层 PCB + Gerber/钻孔/CPL/BOM + 正反面 3D 渲染 + M6 审核说明，DRC **0 违规 / 0 未连接 / 0 原理图差异**。BOM-assembly 的 **44/44 组 LCSC 料号已补齐**，下单工艺已固化（HAL lead-free / 黑色阻焊 + 白色丝印 / 过孔盖油 / 保留 LED 焊盘开窗）；PCB/Gerber/钻孔/CPL 未再改动。

- 板型：55×55 mm 环形板，中心孔 Ø18 mm，4×Ø3.2 mm 固定孔，2 层 1.6 mm，HAL lead-free。
- 关键网络：`SW_A 17.05 mm / 0 via`、`SW_B 18.64 mm / 0 via`、`LDO_FB 5.62 mm / 0 via / 0.25 mm / 纯 B.Cu`、`RTN_U3 22.80 mm / 0 via` 保持关闭；`20V_IR/20V_FUSED` 主干 0.4–0.6 mm（局部颈缩 0.38 mm）；`V_LIMITED` 主储能回路 1.0 mm 单层、过孔 6 个。
- 交付文件：`V1.1/kicad/`、`V1.1/outputs/`、`V1.1/outputs/manufacturing/`、`V1.1/outputs/IR-RING-V1.1-投单包-20270102.zip`、`V1.1/outputs/IR-RING-V1.1-M6-封板审核包-20270101.zip`（历史）。

## 目录

| 路径 | 说明 |
| --- | --- |
| `V1.1/README.md` | V1.1 详细说明、文件清单与 M6 实测状态 |
| `V1.1/kicad/` | 当前正式 KiCad 原理图/PCB/工程文件（已同步 M6 封板候选版） |
| `V1.1/outputs/` | M1–M6 审核记录、制造文件、3D 渲染与最终审核包 |
| `ir-ring-v1-1-参考dacha-施工规格.md` | V1.1 r2 施工基线（BOM 锁 `SFH 4715AS A01`；8 颗 2×4；2.0A/0.30ms） |
| `ir-ring-v1-0-参考dacha-施工规格.md` | V1.0 历史施工规格（已否决方案，保留对比） |

## 投单前剩余确认（非电子布线）

1. BOM/LCSC 已补齐（44/44）并固化下单工艺（`V1.1/outputs/manufacturing/IR-RING-V1.1-下单工艺与BOM采购说明.md`）；结构上仍需确认：C_BULK1/2 选用的 470uF/50V D10×L12.5 mm（`C22469994`）比原 10.5 mm 封装标称高 **2.0 mm**，背面净空需 ≥12.5 mm；若净空不足，需评审 35V 降额料 `C3350`（D10×L10.2）或改结构。
2. CAM-CARRIER V1.2 的 J4 与 J1 线序匹配、LT-9281 镜头配合、灯板与载板叠高 ≥14 mm 干涉检查（含 J1 直插高度）。
3. 板厂选项已固化：HAL lead-free、黑油白字（减少杂散光反射干扰追踪）、过孔盖油、LED 焊盘开窗保留；2 层 1.6 mm 默认叠层不升铜厚。

## 相关跨板文件

- `../interconnect/CAM-CARRIER-IR-RING-V1.1-功率与串数核算表.md`
- `../interconnect/CTRL-8PORT-CAM-CARRIER-ICD-v0.1.md`
- `../interconnect/CAM-CARRIER-IR-RING-V1.1-审查批注-r2.md`
