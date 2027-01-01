# MotraHub-8PORT V5.0（丝印整理定稿版）

日期：2027-01-01

状态：**V5.0 工程定稿版（研究/自用打样，非首板实测放行）**。V4.4 / V4.5 历史基线保留在上一级 `MotraHub/` 目录。

## 本版要点

- **板卡规格**：160×130 mm，4 层嘉立创 JLC04161H-3313（外层 1oz / 内层 0.5oz，不升铜厚）；8×RJ45 保持上下 4+4 贴边；叠层 F.Cu / In1.Cu(GND) / In2.Cu(PWR) / B.Cu。
- **电气闭合**：最终 DRC **0 error / 0 unconnected / 16 warning**；16 条 warning 全部为 16 个 `TPM*`/`TPF*` 测试点封装丝印圆圈移至 `F.Fab` 产生的有意 `lib_footprint_mismatch`；`silk_over_copper`、`silk_overlap`、`text_height`、`via_dangling`、`track_dangling` 全部为 0。
- **丝印整理**：275/275 个元器件位号全部显示，统一 `F.Silkscreen`、0.8×0.8 mm、线宽 0.12 mm、角度 0°；自动避障重排，避开焊盘、原有丝印、过孔与板边。9 条重复板级位号文本移至 `F.Fab`；保留 36 条板级标识；板名更新为 `MotraHub-8PORT V5.0`。
- **板统计**：275 footprints / 1030 pads / 3208 tracks / 1009 vias。
- **PCB SHA-256**：`C1CBC2AD5652AF78D9FCA5D6FFB7C79216ADBA0BB0B1999EC34B1D205508E4E8`。

## 目录结构

| 路径 | 内容 |
|---|---|
| `MotraHub-8PORT-V5.0.kicad_pcb/.kicad_pro/.kicad_sch/.kicad_dru` | KiCad 10 根工程 |
| `MCU_CH32V307.kicad_sch`、`PORT_CH1_8.kicad_sch`、`PWR_INPUT_PD_MUX.kicad_sch`、`SYNC_IO.kicad_sch`、`USB_HS_DATA.kicad_sch` | 层次原理图子图 |
| `lib/`、`fp-lib-table`、`sym-lib-table` | 本地封装库与符号库（`${KIPRJMOD}/lib/...`） |
| `manufacturing/V50_final/` | 最终制造交付包：Gerber、Drill、BOM、CPL、DRC、7 张渲染图、报告、zip |
| `docs/V5.0-交付说明与最终报告.md` | 本轮丝印整理说明、DRC 与投产注意事项 |
| `MANIFEST-SHA256.txt` | 本目录交付文件校验清单 |

## 固件与上游

- 唯一固件标准：`https://github.com/AsterTrack/AsterTrack`（当前可复现 `main` `8c19ffd`；不改源码）。
- 硬件基于 AsterTrack 开源软件与固件推导自研；上游仅开源软件/固件，未开源硬件。

## 投产前仍需人工确认

1. 16 条 `lib_footprint_mismatch` 仅来自 TPM/TPF 测试点丝印圆圈移 `F.Fab`，不影响焊盘/铜/阻焊；只读 Gerber 打样无影响。
2. 核心区个别位号（C108、D22、C10、C41 等）距自身器件较远，建议按 `manufacturing/V50_final/V5_core.png` 做一次人工丝印目检。
3. USB 90Ω / RS-422 100Ω 阻抗、板厂 DFM 与首板实测项仍按前序报告保持 OPEN。
