# MotraHub-8PORT V5.1（全连接封板与制造发布版）

日期：2027-01-02

状态：**V5.1 正式封板/研究自用打样版（含 2027-01-02 审核整改）**。V5.0 保留为上一版基线；本版在不推翻布局、不改 CHASSIS_GND、不改 RJ45 1↔2 的前提下完成全部网络连接、电气/规则清零与版本统一；2027-01-02 完成端口限流下调与输入连接器更换。V5.1 整改后 DRC 仍为 0/0/0。

## 本版结果

- **DRC 全清零**：正式工程目录执行 `kicad-cli pcb drc --format json --severity-all --schematic-parity` 实测 **0 violations / 0 unconnected / 0 schematic parity**（错误、警告、未连接和原理图一致性全部 0；沿用工程既有 7 项 ignored_checks）。
- **连接**：全部网络连通；GND 孤岛、3V3 最后 1 条、110/110 低速与差分连接全部收齐。
- **线宽/制造**：4 层嘉立创 JLC04161H-3313（外层 1oz / 内层 0.5oz，不升铜厚）；板框 160×130 mm；全板最小线宽 0.15 mm；PTH/NPTH 分离钻孔（PTH 1297 孔 / NPTH 22 孔）。
- **版图统计**：275 footprints / 1140 pads（含机械/工艺焊盘）/ 3801 track segments / 1203 vias；过孔规格 0.6/0.3 mm 588 个、0.5/0.3 mm 615 个。
- **端口限流（2027-01-02）**：`R28–R35` 由 `20k 1% / 0.57A` 改为 `24k 1% / 0.50A`；8 口限流合计 8×0.50 A + 0.85 A 辅助 = **4.85 A**（原 5.41 A > 5 A 输入预算），每口按 0.50 A 额定；限流后仍需按 6 A/120 W 输入或总输入电流监测留裕量。
- **J3 输入连接器（2027-01-02）**：由 `AMASS_XT30PW-M` 换为 `DORABO DB2ERC-5.08-2P-BK` 5.08 mm 右弯插拔式接线端子（LCSC **C430456**；此前记录的 C426101 有误，以 C430456 为准），自定义封装 `DORABO_DB2ERC-5.08-2P-BK`（PTH 1.70 mm，2 pin；pin1=GND、pin2=EXT_CONN_VBUS），J3 位于 (150.0,70.0) rot90，本体前沿与板边齐。
- **EXT_VBUS_FUSED**：F.Cu 2.0 mm、B.Cu 3.0 mm 主链 32.38 mm、B.Cu 2.0 mm 并联段 9.39 mm，合计 11 个过孔；F2 出口 F.Cu 仍为 2.0 mm，未强推 2.5 mm（沿用“不制造新 DRC、不移动 C84/C85”的保守收口）。
- **EXT_CONN_VBUS**：F.Cu 3.0 mm、9 段、总长约 10.45 mm、0 过孔；J3 焊盘改小后删除原 XT30 定位/安装孔及 2 个冲突 GND via，新增短走线与 2 个 J3 PTH 孔。
- **Pn_VCC**：P0–P7_VCC 主干保持 1.0 mm，全部过孔仍为 0.6/0.3 mm 标准规格。
- **GND/Y1**：Y1/C9/C10 外围补充 GND 护环/回流过孔；修复全部 GND 孤岛（含 9 处 0.5/0.3 mm GND via-in-pad，Pn_VCC 未缩孔）。
- **R17 courtyard 收敛**：R17 位于 R103/R18 之间，三者焊盘间隙合规但标准 0603 courtyard 名义边界重叠；为 R17 单独建立 `R_0603_1608Metric_CY`（仅把 courtyard 宽度从 ±0.73 收到 ±0.60 mm，焊盘/本体/钢网/阻焊不变），并同步原理图 Footprint 字段；其余 89 个 0603 保持原封装。

## 目录结构

| 路径 | 内容 |
|---|---|
| `MotraHub-8PORT-V5.1.kicad_pcb/.kicad_pro/.kicad_sch/.kicad_dru` | KiCad 10 正式根工程（版本号、标题栏、丝印统一 V5.1） |
| `MCU_CH32V307.kicad_sch`、`PORT_CH1_8.kicad_sch`、`PWR_INPUT_PD_MUX.kicad_sch`、`SYNC_IO.kicad_sch`、`USB_HS_DATA.kicad_sch` | 层次原理图子图 |
| `lib/`、`fp-lib-table`、`sym-lib-table` | 本地封装库与符号库 |
| `manufacturing/V51_final/` | 制造交付包：Gerber、拆分 Drill、BOM、CPL、Assembly.pdf、DRC_final.json、7 张渲染图、报告、zip |
| `docs/V5.1-交付说明与最终报告.md` | 实测数据、变更说明与投产注意事项 |
| `MANIFEST-SHA256.txt` | 本目录交付文件校验清单 |

## 投产前人工确认

1. `EXT_VBUS_FUSED` 的 F2 出口 F.Cu 仍为 2.0 mm（B.Cu 3.0 mm 主链与 2.0 mm 并联段已保留）；若要求 F2 出口严格 ≥2.5 mm，需下一轮允许移动 C84/C85 吸收电容。
2. 9 处 GND via-in-pad 采用 0.5/0.3 mm（孔 0.3 mm 不变，焊环 0.10 mm）；全板 GND 过孔本就大量使用 0.5/0.3 mm，Pn_VCC 保持 0.6/0.3 mm。若板厂对盘中孔另有塞孔/填孔要求，按常规树脂塞孔说明执行。
3. **J3 输入连接器**：`DORABO DB2ERC-5.08-2P-BK`（LCSC C430456），2P 5.08 mm 右弯插头；实物核对 pin1=GND、pin2=EXT_CONN_VBUS（+20 V）；额定 15 A，插拔式端子需配对应插头。
4. **端口限流**：`R28–R35=24k 1%` 对应 0.50 A/口，8 口+辅助合计 4.85 A；首板按每口 0.50 A 验证限流点与总输入温升，建议输入按 6 A/120 W 留量或增加总输入电流监测。
5. USB 90 Ω / RS-422 100 Ω 阻抗、板厂 DFM 与首板电气实测保持 OPEN。
6. R17 使用紧凑 courtyard 封装 `R_0603_1608Metric_CY`（仅 courtyard，不影响贴装焊盘）。

## 固件与上游

- 唯一固件标准：`https://github.com/AsterTrack/AsterTrack`（当前可复现 `main` `8c19ffd`；不改源码）。
- 硬件基于 AsterTrack 开源软件与固件推导自研；上游仅开源软件/固件，未开源硬件。
