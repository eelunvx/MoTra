# Changelog

All notable changes to MotraHub-8PORT are documented here.

## [v4.5.1] — 2026-12-31 — Manufacturing package closure (place26, PCB unchanged)

### Fixed
- **CPL regenerated from V4.5 PCB**: all 217 SMT rows now match BOM-SMT values (`R36–R43=215k`, `Y1=8MHz 12pF SMD3225-4P`); raw CPL files synchronized.
- **Drills split**: `manufacturing/V45_place26/drill/` now contains separate `-PTH.drl` (738 holes) and `-NPTH.drl` (22 holes), each with drill map PDF and report; hole counts identical to V4.4 place22.
- **Manufacturing note updated to V4.5/place26**: current hashes, 215 kΩ OVP, 20V_BUS U22 detour, anti-mistake silkscreen, 20 V/6 A supply requirement, finish/impedance notes, and explicit warning to use `manufacturing/V45_place26/` instead of `V44_place22/`.

### Verified
- CPL ↔ BOM-SMT: 217/217 refs, 0 missing, 0 extra, 0 value mismatches.
- PTH 738 / NPTH 22 holes identical to V4.4 place22; file headers declare Plated/PTH and NonPlated/NPTH.
- PCB SHA-256 unchanged: `55ba68982bc63e36f9f1497a3277fc371894534fde88670d4826f149fec07efd`; no copper/schematic changes.

## [v4.5.0] — 2026-12-31 — Evaluation ECO (place26, based on v4.4.0 place22)

### Fixed
- **TPS26600 OVP division**: `R36–R43` changed 191 kΩ → **215 kΩ 1% 0603** (`0603WAF2153T5E`, LCSC C22954). Typical rising OVP becomes 26.78 V (min 26.33 V, max 27.56 V), above LM74800-Q1 max rising threshold 25.47 V, removing two-stage OVP inversion. `R5/R6` and `R44–R51` unchanged.
- **20V_BUS detour around U22**: retained the series 20V_BUS bridge (deleting it left P0–P3 unpowered, confirmed by DRC), but rerouted the B.Cu 3.0 mm bridge from x=15 through x=20 between y=53.5 and 62.5 so no 20V_BUS copper overlaps U22. B.Cu GND restored under U22.
- **Single-supply silkscreen warnings**: added `USB DATA ONLY / NEEDS J3 20V` near J2 and `SWD 3V3 / NO J3 20V` near J13.
- **Parity cleanup**: PCB value of Y1 synchronized to schematic; FID1–FID3 marked board-only.

### Verified
- KiCad DRC (with `--schematic-parity --severity-all`): **0 violations / 0 unconnected / 0 parity issues**.
- KiCad ERC: **0 violations**.
- Full netlist parity: **898/898 nodes, 261/261 nets, 0 differences**.
- Board stats: 236 footprints / 1070 pads / 1881 tracks / 642 vias / 4 zones; 160×130 mm, 1.6 mm, 4-layer JLC04161H-3313.
- USB_DP = 62.3619 mm, USB_DM = 62.3623 mm.

### Notes
- V4.5 keeps the existing USB routing topology and all other placement. The full "right-side C-shaped 20V spine" was not adopted because the top bus is blocked from the input node by P3 signals and input protection; the local U22 detour gives the EMC/GND benefit with minimal regression risk.
- New manufacturing outputs and updated BOM/schematic are under `manufacturing/V45_place26/`; report: `docs/V4.5-place26-外部评审核实与ECO整改报告.md`.

## [v4.4.0] — 2026-12-30 — First GitHub baseline (place22)

### Fixed
- **J2 USB-C orientation**: rotated 180° from `(5.3,58.0) rot90` to `(3.65,58.0) rot270`; the USB-C opening now faces the left board edge/exterior. Verified against the official HRO TYPE-C-31-M-12 3D model.
- **J2 local routing**: re-routed USB_CC1/USB_CC2, USB_VBUS_SENSE, USB_DP/USB_DM, GND and CHASSIS_GND around the new position; avoided the B.Cu 20V_BUS keep-out region (x≈13.5..16.5 mm).
- **USB differential length**: USB_DP = USB_DM = 62.362 mm (0.000 mm skew).
- **Footprint/silkscreen**: removed conflicting J2 connector outline silkscreen, moved the `J2` reference label to `(4.5,51.7)`, and synchronized the local `CTRL-8PORT` footprint library.

### Verified
- KiCad DRC: **0 violations / 0 unconnected**.
- KiCad ERC: **0 violations**.
- Schematic/PCB netlist parity: **898/898 nodes, 261/261 nets, 0 differences**.
- Board statistics: 236 footprints / 1070 pads / 1877 tracks / 642 vias / 4 zones; outline 160×130 mm, 4-layer JLC04161H-3313 stackup (outer 1 oz / inner 0.5 oz).

### Notes
- This is a **prototype-ready engineering package**, not a first-article tested release. Impedance control (USB 90 Ω, RS-422 100 Ω), board-house DFM and first-board measurements remain open items documented in `docs/`.
- Routing-strategy retrospective is included in `docs/V4.4-place22-J2 USB-C方向与USB布线修正报告.md`: the inherited per-net A* router lacks bend/layer/channel planning, which explains the irregular inherited routing. A full-board global re-route is a future cleanup task; this baseline only changes J2 and its local USB area.
- Previous local iteration history (place08–place21) remains in the local Git `master` branch and is not part of the first GitHub baseline.

## V5.0 2027-01-01（电气 DRC 闭合版）
- 完成 EXT_ADC / U7_RX / U7_TX / U2_TX / U2_RX 剩余信号布线，全板 DRC 0 error、0 unconnected。
- 完成 GND 缝合 via 全板铺地连接及 C118.2、U19.2、D46.3 局部地连接。
- 交付 Gerber/Drill/BOM/CPL/DRC/渲染图制造包（83 条非电气 silk/dangling warning 保留）。

## V5.0 2027-01-01（丝印整理定稿版）
- 275/275 个元器件位号全部显示：统一 F.Silkscreen、0.8×0.8 mm、线宽 0.12 mm、角度 0°；自动避障重排，避开焊盘、丝印图形、过孔与板边。
- 16 个 TPM/TPF 测试点封装丝印圆圈移至 F.Fab（消除 silk_over_copper；产生 16 条有形 lib_footprint_mismatch warning）。
- 9 条重复板级位号文本移至 F.Fab；保留 36 条板级丝印；旧板名更新为 `MotraHub-8PORT V5.0`。
- 清理 2 个悬空过孔（EXT_VBUS_FUSED、U6_RX）、1 条 U2_RX 重复短线；收回 EXT_SW B.Cu 冗余悬空尾端至过孔(133.9,81.25)。
- 最终 DRC：**0 error / 0 unconnected / 16 warning（全为上述有意 lib_footprint_mismatch）**；丝印/悬空/线高类 warning 清零。
- 全部交付文件已刷新：PCB/Gerber/Drill/DRC/7 张渲染图/报告/zip；板统计 275 footprints / 1030 pads / 3208 tracks / 1009 vias；PCB SHA-256 `C1CBC2AD5652AF78D9FCA5D6FFB7C79216ADBA0BB0B1999EC34B1D205508E4E8`。


