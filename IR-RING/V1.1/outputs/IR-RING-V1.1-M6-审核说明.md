# IR-RING V1.1 M6 封板候选包说明（2027-01-01）

## 2027-01-02 投单前闭环更新
- `IR-RING-V1.1-BOM-assembly.csv` **44/44 组 LCSC 料号已补齐**（覆盖 SMT 87 颗，顶面 9 / 底面 78）；`J1` 手焊采购料号 `C144395` 已补入 `IR-RING-V1.1-BOM-excluded.csv`。完整逐项清单与规格/库存快照见 `manufacturing/IR-RING-V1.1-下单工艺与BOM采购说明.md`。
- 重点核对：D1–D8=`C2900408`（OSRAM **SFH 4715AS A01**，850nm 高脉冲 A01 版，非普通 SFH 4715AS）；U1/U2=`C22360629`（**TPS922055DMTR**，055 非 054）；U3=`C2862873`（TPS26625DRCR）；U4=`C55006`（TPS7A4001DGNR）；U5=`C352969`（SN74LVC1G123**DCUR**，DCU/VSSOP-8 P0.5）；U7=`C91874`（SN74LVC2G32**DCUR**，DCU/VSSOP-8）；F1=`C54934513`（JFC1206-0750TS，0.75A 63V 慢断 1206）；L1/L2=`C2687402`（Bourns SRP7028A-100M，10uH Isat 6A / Irms 3.5A）。
- C_BULK1/2 选用 `C22469994`（FOLLON EFVM050ADA471M10C0，470uF ±20% 50V，SMD **D10×L12.5mm**）；直径 10mm 可落原 10mm 焊盘，但高度比封装标称 10.5mm 多 **2.0mm**，投单/装机前必须确认背面净空 ≥12.5mm（若不足可评审 35V `C3350` D10×L10.2 或改结构）。
- 下单工艺固化：2 层 1.6mm、FR4 默认叠层外层 1 oz、**HAL lead-free**、**黑色阻焊 + 白色丝印**、过孔盖油、保留 LED 焊盘开窗（D1–D8 每颗 3 个独立 F.Mask 开窗，共 24 个）；PCB/Gerber/钻孔/CPL 未改动，DRC 仍 0/0/0，PCB 规范 LF SHA-256 `c586c1eeca6bf9a3c916a61abf58b363be6afda3fd0c6dab3109449c08efe5a5` 不变。

## 结论
**M6 局部重摆 + 拆线重布完成，DRC 0/0/0，已输出完整 M6 审核包、制造文件与正反面 3D 渲染。** 本轮真正关闭了 20V 主干、F1/U3 周边信号走廊、LDO_FB 闭环以及 V_LIMITED 的 C_BULK1↔C_BULK2 主储能回路与 1 个主干过孔；V_LIMITED 的其余 0.15 mm 逻辑/分压支路和 20V_FUSED 右侧长支路仍保留细线（详见下方残留项）。本包作为 M6 最终封板核对包，原始 `kicad/IR-RING-V1.1.kicad_pcb` 与 `outputs/manufacturing/`（M4）未覆盖，待核对后同步。

## 实测状态
- DRC：violations 0 / unconnected 0 / schematic_parity 0
- 走线：**1401 段**（F.Cu 593 / B.Cu 808），过孔 **113**（较 M4 114 减少 1），最小线宽 0.1500 mm
- LDO_FB：**5.62 mm / 0 过孔 / 0.25 mm / 纯 B.Cu / 0.15 占比 0%**（保持关闭）
- SW_A：17.05 mm / 0 过孔 / 0.15 占比 0%（保持关闭）
- SW_B：18.64 mm / 0 过孔 / 0.15 占比 0%（保持关闭）
- RTN_U3：22.80 mm / 0 过孔 / 纯 B.Cu（保持与 IGND 隔离）

| 网络 | 总长 mm | 过孔 | 0.15 mm 长度 / 占比 | 本轮线宽分布（mm） | 状态 |
|---|---:|---:|---|---|---|
| 20V_IR | 43.75 | 1 | 19.18 / 43.8% | 0.15:19.18(F.Cu测试点支路), 0.38:1.80, 0.5:19.66, 0.8:3.12 | B.Cu 主干达标（C_SHDN 焊盘间隙 0.38 颈缩）；F.Cu TP1 支路仍 0.15 |
| 20V_FUSED | 43.70 | 0 | 28.09 / 64.3% | 0.15:28.09(右侧长支路), 0.4:6.80, 0.5:2.65, 0.6:2.01, 0.8:4.14 | F1/U3/R_UV1/R_SHDN1 主干 0.4–0.6；右侧长支路仍 0.15 |
| V_LIMITED | 189.45 | **6** | 93.68 / 49.5% | 0.15:93.68, 0.25:0.23, 0.4:6.33, 0.6:15.37, 0.8:44.57, 0.9:4.20, 1.0:25.06 | C_BULK1↔C_BULK2 主回路 1.0 mm 单层无过孔；主干过孔 7→6；其余逻辑/分压支路保留 0.15 |

## 本轮 M6 具体改动
1. **小幅重摆**
   - `F1`：x -0.2 mm、y +0.8 mm（B.Cu，现位置约 -5.4, 18.6），与 J1/U3/R_UV1 courtyard 均无重叠。
   - `R_UV1`：y +0.4 mm（B.Cu，现位置 -5.2, 21.6），给 F1 焊盘间隙与 20V 主干让出通道。
   - `OVP_FD` 过孔由 (-5.28, 23.05) 上移到 (-5.28, 23.50)，F.Cu 对应起点同步调整；其余信号器件未动。
2. **U3 周边与 20V 主干重布**
   - `20V_IR`：删除旧左主干，新建 B.Cu 0.5 mm 主干 `J1→顶部→左外侧→F1.1`；在 C_SHDN1 两焊盘间只能以 0.38 mm 穿过（焊盘间隙 0.64 mm，0.4 mm 会触犯 0.127 mm 间距），其余主干 0.5 mm。F.Cu 至 TP1 的 0.15 mm 测试点支路保留。
   - `20V_FUSED`：删除旧左侧蛇形，新建 F1.2→U3.1 0.5 mm、U3.1→旧右侧支路 0.6 mm、F1.2→R_UV1.1→R_SHDN1.1 0.4 mm 分支；0 过孔。右侧 C_IN/C_TVS 长支路保留原 0.15 mm。
   - `UVLO_FD / SHDN_FD / OVP_FD`：全部删除旧本地绕线并重布；三条信号在 F1 焊盘间隙内按 SHDN / OVP / UVLO 分层走线；OVP 保留原 F.Cu 过孔与远端 R_OV1.1 链路，R_UV2.2 侧另建绕行接回 via(-5.28,23.50)。三条信号仍为 0.15 mm 低速检测线。
3. **V_LIMITED 抓大放小**
   - 将 C_BULK1↔C_BULK2 主储能回路从 y=-21.69 的 0.15 mm 细线改道至 y=-22.40，**1.0 mm 宽、单层 B.Cu、0 过孔**（3 段：C_BULK2→底部横线→C_BULK1）。
   - C_BULK2 向上至 TP2/C_VLIM 节点主干加宽到 0.6 mm；其余无空间处做少量 DRC 安全加宽（0.4–0.6 mm）。
   - 合并 D2 侧并联过孔 (9.15,-14.09) / (9.63,-13.69)：删除前者、保留 (9.63,-13.69)，F.Cu 以 0.8 mm 短线接通；V_LIMITED 过孔 7→6，整板过孔 114→113。
   - 未强行把所有 U1/U2/D9/D10 支路拉到 0.8–1.0 mm：U1 输入侧受 DGND 走廊限制、逻辑/分压支路（U3.10/U4.8 等）保持 0.15 mm，避免为了加宽破坏地回流与信号完整性。

## 制造文件核对
- Gerber：9 个标准层（F/B.Cu、F/B.Paste、F/B.Silkscreen、F/B.Mask、Edge.Cuts），`IR-RING-V1.1-job.gbrjob`：Revision **V1.1**、Finish **HAL lead-free**、2 层、板厚 1.6 mm。
- 钻孔：PTH **117 孔**（0.30 mm×110、0.40 mm×2、0.45 mm×1、0.95 mm×4），NPTH **4 孔**（Ø3.2 mm×4）；比 M4 少 1 个 0.30 mm 过孔，对应合并后的 V_LIMITED 过孔。
- 贴装：SMT 贴装 87 个（bottom 78 / top 9）；J1 单列手焊；`F1`（-5.40, 18.60）与 `R_UV1`（-5.20, 21.60）坐标已同步更新，M5 的 LDO 重摆（R_LDO1/2、C_LDO_OUT1 至顶层等）也一并反映在 M6 CPL/BOM 中。
- BOM：`IR-RING-V1.1-BOM-assembly.csv` 44 组/位号、SMT 87 颗；原始 M6 输出时 LCSC 列曾为空，**2027-01-02 已补齐 44/44**，重点核对结果见上方“投单前闭环更新”与 `manufacturing/IR-RING-V1.1-下单工艺与BOM采购说明.md`。

## 下单前仍需确认（非电子布线）
1. BOM LCSC 已补齐（44/44）；结构上仍需确认 C_BULK 高度 12.5mm 背面净空、J1 直插高度与灯板/载板叠高 ≥14mm。
2. CAM-CARRIER V1.2 的 J4 与 J1 线序匹配、LT-9281 镜头配合、灯板与载板叠高 ≥14 mm 干涉检查。
3. 板厂选项已固化：HAL lead-free、黑油白字（减少杂散光反射干扰追踪）、过孔盖油、LED 焊盘开窗保留；2 层 1.6mm 嘉立创默认叠层不升铜厚。

## 包内文件
- `IR-RING-V1.1-M6.kicad_pcb/.kicad_pro/.kicad_prl`
- `IR-RING-V1.1-M6-DRC.json`、`IR-RING-V1.1-M6-audit.json`
- `manufacturing/gerber/*`、`manufacturing/drill/*`、`manufacturing/IR-RING-V1.1-CPL*.csv`、`manufacturing/IR-RING-V1.1-BOM*.csv`
- `M6-3D-top.png`、`M6-3D-bottom.png`
