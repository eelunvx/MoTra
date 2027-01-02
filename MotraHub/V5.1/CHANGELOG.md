# MotraHub-8PORT V5.1 变更记录

日期：2027-01-02

## 2027-01-02 审核整改（V5.1 同版号制造包更新）

1. **端口限流下调**：`R28–R35` 由 `20k 1% / 0.57A` 改为 `24k 1% / 0.50A`（原理图、PCB、BOM 同步）；8 口限流合计 8×0.50 A + 0.85 A 辅助 = 4.85 A，低于原 5.41 A，避免超过 5 A 输入预算；仍建议输入按 6 A/120 W 留量或增加总输入电流监测。
2. **J3 输入连接器更换**：由 `AMASS_XT30PW-M` 换为 `DORABO DB2ERC-5.08-2P-BK`（5.08 mm 右弯插拔式端子，LCSC C430456；此前 C426101 记录有误，以 C430456 为准）。新建 `lib/CTRL-8PORT.pretty/DORABO_DB2ERC-5.08-2P-BK.kicad_mod`，2 个 PTH 1.70 mm 焊盘；J3 放置 (150.0,70.0) rot90，pin1=GND、pin2=EXT_CONN_VBUS，本体前沿与板边齐。
3. **版本同步/必填项**：同步 `PWR_INPUT_PD_MUX.kicad_sch`、`PORT_CH1_8.kicad_sch`、PCB；删除旧 XT30 的 2 个安装孔与 2 个冲突 GND via，新增 3.0 mm F.Cu 短走线并重灌全部铜区；重导 Gerber、PTH/NPTH、BOM、CPL、Assembly.pdf、DRC_final.json 与渲染图。
4. **复验**：DRC **0 violations / 0 unconnected / 0 schematic_parity**；版图统计 275 footprints / 1140 pads / 3801 track segments / 1203 vias；钻孔 PTH 1297 孔 / NPTH 22 孔；BOM_components 274 行非 DNP、BOM_grouped 79 行/251 颗、CPL 251 行。
5. **最终 PCB SHA-256**：`8f14aea3f96db02c77ba3dd5c1b5850f9c555a13476925673f90985e61a02b78`。

## 相对 V5.0（09ac901）的主要变更

1. **完成全板剩余连接**
   - 低速控制/检测/LED 网络按“先近后远、先密后疏”分批收齐（ILIM、SHDN、OVP、DVDT、FLT、IMON、LED 等），HTSSOP-16 出口局部使用 0.15 mm 细线与 0.127 mm 净空，全部 110/110 收齐。
   - RS-422 16 对差分对内差压到 ≤0.30 mm（TX 0.03–0.30 mm、RX 0.03–0.28 mm）；RS/VCC 硬件冲突清零。
   - TPM7 移至 (144.6, 95.3) 并用 0.15 mm F.Cu 连至 P7_IMON 既有 via；TPM2 调整为可连接位置，消除最后 1 条 unconnected。

2. **GND 孤岛与 3V3 收尾**
   - 修正 occupancy 双面判定及岛归属后，补 GND 过孔：U14/U15/U16 pin3 及多处分区岛采用 0.6/0.3 mm；U10–U13 pin3、U11/U12 pin9 及 U11/U12/U13 pin8 共 9 处采用 0.5/0.3 mm via-in-pad 直接接入 GND 平面。
   - U11/U12/U13 pin8 下方 B.Cu 的 LED3、LED5、P1_SHDN、P3_SHDN 局部改道，消除与隔离岛冲突。
   - U18.8 的 3V3 用 0.2 mm F.Cu 补 12 段连至既有 3V3 via。

3. **规则与非电气 DRC 清零**
   - 清除 6 个重复 Pn_VCC via；TestPoint_1.0mm 库更新为 F.Fab 圆圈并同步，`lib_footprint_mismatch` 16 条清零。
   - 隐藏/移走 U18、TPF2、TPM7、C100、R24–R27、R17、R18 等冲突位号丝印；板级文本移至 F.Fab，`silk_over_copper`/`silk_overlap` 清零。
   - R17 采用紧凑 courtyard 封装 `CTRL-8PORT:R_0603_1608Metric_CY`（仅 F.CrtYd 局部 Y 半宽 ±0.73→±0.60 mm），同步原理图 Footprint 字段；消除最后 3 条 `courtyards_overlap`，焊盘与铜层无改动。

4. **原理图一致性清零**
   - PCB 侧 11 个未连接引脚网络名 `/` → `{slash}`（U1 PD8–PD15、PB5、PB8、PB9）。
   - MCU_CH32V307.kicad_sch 中 U30/U31 Footprint 改为 `TSSOP-16_4.4x5mm_P0.65mm`。
   - PWR_INPUT_PD_MUX.kicad_sch 中 C123（DNP）设为 `on_board no`。
   - Y1、D44 Datasheet 字段补齐；R131 清除 `FP_EXCLUDE_FROM_BOM`、保留 DNP。

5. **版本统一与发布**
   - 根工程、子原理图、标题栏、板面丝印统一为 V5.1；日期 2027-01-01。
   - 制造包含 Gerber、拆分 PTH/NPTH 钻孔及图/报告、BOM_components.csv、BOM_grouped.csv、CPL_TOP/BOTTOM、Assembly.pdf、DRC_final.json、7 张渲染图、报告与 zip。

## 复核结果

- `kicad-cli pcb drc --format json --severity-all --schematic-parity`：**0 violations / 0 unconnected / 0 schematic_parity**。
- 最终 PCB SHA-256：`8f14aea3f96db02c77ba3dd5c1b5850f9c555a13476925673f90985e61a02b78`。
