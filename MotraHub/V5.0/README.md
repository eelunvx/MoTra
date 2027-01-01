# MotraHub-8PORT V5.0（定向重布/评审整改版）

日期：2027-01-01

状态：**V5.0 工程整改版（研究/自用打样，非首板实测放行）**。V4.4 / V4.5 历史基线保留在上一级 `MotraHub/` 目录。

## 本版要点

- **板卡规格**：160×130 mm，4 层嘉立创 JLC04161H-3313（外层 1oz / 内层 0.5oz，不升铜厚）；8×RJ45 保持上下 4+4 贴边；叠层 F.Cu / In1.Cu(GND) / In2.Cu(PWR) / B.Cu。
- **DRC 复核**：正式工程目录 `kicad-cli pcb drc --severity-all` **0 error / 0 unconnected / 16 warning**；16 条 warning 全部为 16 个 `TPM*`/`TPF*` 测试点封装丝印圆圈移至 `F.Fab` 产生的有意 `lib_footprint_mismatch`；`track_width`、`clearance`、`silk_over_copper`、`silk_overlap`、`silk_edge_clearance`、`text_height`、`hole_to_hole`、`via_dangling`、`track_dangling` 全部为 0。
- **电源重布**：`EXT_CONN_VBUS` 全程 3.0 mm；`EXT_VBUS_FUSED` 主链 3.0 mm B.Cu（32.38 mm）+ 2.5 mm F.Cu 汇流条（保留 F2 出口 9.26 mm 2.0 mm 短瓶颈）；`EXT_SW` 主链 2.5 mm F.Cu；`20V_BUS` 用 F.Cu 25.03 mm² 灌铜区（等效约 5.6 mm）+ In2.Cu 20V_BUS 环带；`P0–P7_VCC` 主干 1.0 mm；`USB_VBUS_SENSE` 0.4 mm、`3V3_USB` 0.5 mm。
- **USB 差分**：主对 `USB_DP`/`USB_DM` 全部回到 F.Cu、0 过孔、0.18 mm、中心距 0.42 mm，实测 70.73/69.84 mm，长度差 0.89 mm ≤1 mm；`USB_DP_MCU` 全 F.Cu；`USB_DM_MCU` 仍有 2 过孔/B.Cu 7.67 mm 短跨接（固定布局下 R17/R18 口袋拓扑妥协）。总长 ≤45 mm 未达成（固定布局物理不可达），如实记入报告。
- **RS-422**：8 路 32 网全部 0.18 mm、对内等长 ≤1.22 mm；仍为 F.Cu+B.Cu 混合（每网络 B.Cu 5.66–35.28 mm、2–6 过孔），未全 F.Cu，如实记入报告。
- **丝印**：J2 `USB DATA +` / `MCU 3V3 ONLY`；J4 `SYNC A/B RS-485` / `TERM DNP`；J13 `SWD 3V3` / `NO J3 20V` / `NO USB`；旧文本 0 残留；275/275 位号全部可见，丝印类 DRC 0。
- **GND/线宽/铺铜**：修复全部 GND 孤岛（含 C102.2、空铜岛 via）；全板最小线宽 0.15 mm（C118.2 GND 折线避开 C118.1/U1 pad48，DRC 0）；In2.Cu 20V_BUS 与 3V3 实测最小隔离 2.51 mm ≥0.8 mm。
- **钻孔**：已拆分为 `-PTH.drl`（1130 孔）与 `-NPTH.drl`（22 孔），附各自钻孔图与 `-drill.rpt`；旧混合 `.drl` 已删除。
- **板统计**：275 footprints / 3720 tracks / 1034 vias；PCB SHA-256：`188BB921F4E9C2526D50AA7E9B2BBA66B96BDCD7A693D9F3852E6AFD2709A167`。

## 目录结构

| 路径 | 内容 |
|---|---|
| `MotraHub-8PORT-V5.0.kicad_pcb/.kicad_pro/.kicad_sch/.kicad_dru` | KiCad 10 根工程（原理图未改动） |
| `MCU_CH32V307.kicad_sch`、`PORT_CH1_8.kicad_sch`、`PWR_INPUT_PD_MUX.kicad_sch`、`SYNC_IO.kicad_sch`、`USB_HS_DATA.kicad_sch` | 层次原理图子图 |
| `lib/`、`fp-lib-table`、`sym-lib-table` | 本地封装库与符号库（`${KIPRJMOD}/lib/...`） |
| `manufacturing/V50_final/` | 最终制造交付包：Gerber、拆分 Drill、BOM、CPL、DRC、7 张渲染图、报告、zip |
| `docs/V5.0-交付说明与最终报告.md` | 整改实测数据、DRC 与投产注意事项 |
| `MANIFEST-SHA256.txt` | 本目录交付文件校验清单 |

## 固件与上游

- 唯一固件标准：`https://github.com/AsterTrack/AsterTrack`（当前可复现 `main` `8c19ffd`；不改源码）。
- 硬件基于 AsterTrack 开源软件与固件推导自研；上游仅开源软件/固件，未开源硬件。

## 投产前仍需人工确认

1. 16 条 `lib_footprint_mismatch` 仅来自 TPM/TPF 测试点丝印圆圈移 `F.Fab`，不影响焊盘/铜/阻焊；只读 Gerber 打样无影响。
2. `EXT_VBUS_FUSED` 的 F2 出口 9.26 mm 2.0 mm 短瓶颈受 C84/C85 吸收回路布局限制，未强推到 2.5 mm；如需严格 2.5 mm 需下轮允许移动 C84/C85。
3. USB 主对约 70 mm（未达 45 mm 建议）且 `USB_DM_MCU` 有短 B.Cu 跨接；RS-422 为 F/B 混合（未全 F.Cu）；USB 90 Ω / RS-422 100 Ω 阻抗、板厂 DFM 与首板实测项保持 OPEN。
4. 核心区个别位号（C108、D22、C10、C41 等）距自身器件较远，建议按 `manufacturing/V50_final/V5_core.png` 做一次人工丝印目检。
