# IR-RING V1.1 工作目录

**状态：** M1 原理图已生成并通过 ERC/网表校验；规划审核稿 v0.3 与机械摆位 v0.3 已完成，**待用户审核后进入 M2 布局**。  
**基线规格：** `../ir-ring-v1-1-参考dacha-施工规格.md`

## 本目录内容

| 文件 | 说明 |
| --- | --- |
| `IR-RING-V1.1-完整规划-审核稿-v0.3.md` | **当前完整规划审核稿（先看这份）**：已合入 4 项复核整改 + TPS26625 RTN/GND、VSON-10、UVLO/OVP 三电阻链等手册复核修正，并记录 M1 结果 |
| `IR-RING-V1.1-完整规划-审核稿-v0.2.md` | 上一版规划（历史） |
| `IR-RING-V1.1-画板前校核与待决项-v0.1.md` | 首轮 Gate 1/2/3 校核记录（历史） |
| `kicad/IR-RING-V1.1.kicad_sch` + `01..07_*.kicad_sch` | M1 原理图根页 + 7 个功能子页（KiCad 10） |
| `outputs/IR-RING-V1.1-M1-原理图.pdf` | 8 页原理图 PDF（含层次索引） |
| `outputs/IR-RING-V1.1-M1-00_层次索引.png` … `-07_LED串.png` | 原理图逐页 PNG 预览 |
| `outputs/IR-RING-V1.1-ERC.rpt` | ERC 报告：0 违规 |
| `outputs/IR-RING-V1.1.net` | 网表：60 网络 / 100 位号；133 项连接检查 0 失败 |
| `outputs/IR-RING-V1.1-BOM.csv` / `-BOM-grouped.csv` | 100 行 BOM / 56 组分组 BOM |
| `outputs/IR-RING-V1.1-机械摆位-v0.3.png` / `.pdf` / `-checks.json` | 55×55 机械摆位 v0.3（D9/D10 与 R_sense 已对调） |
| `work/generate_sch_ir_ring_v11.py` | 原理图生成脚本 |
| `work/verify_m1.py` | 网表连接校验脚本（133 checks, 0 failed） |
| `work/layout_study.py` | 机械摆位图与几何检查生成脚本（v0.3 坐标） |
| `work/ref_dacha/` | Dacha 参考工程导出资料 |
| `work/ref_datasheets/` | SFH 4715AS A01、TPS922055、TPS2662x、SN74LVC1G123 等数据手册 |

## 当前基线（v0.3）

1. J1 = **JST-XH B4B-XH-A 1×04 P2.50mm 立贴带防呆**；pin1 20V_IR / pin2 IGND / pin3 IR_STROBE / pin4 EN_DBG。
2. 1.8 V 逻辑轨由 TPS7A4001 产生，R_LDO1=53.6k / R_LDO2=100k → 1.802 V。
3. F1=0.75A/63V 慢断；TPS26625 250mA 预充，RTN 与 GND 分开，UVLO/OVP 三电阻链 287k/8.25k/14.7k。
4. 驱动：2×TPS922055，R_sense=2×200mΩ 1% 1206 并联，D9/D10=V8PM10S TO-277A，L=10µH 7.3×6.6。
5. 机械：55×55，中心孔 Ø18，固定孔 4×Ø3.2/50×50，D9/D10 在 (±14.2,−1.0)，R_sense 在 (±14.2,−5.5)。

## 下一阶段

用户审核 v0.3 并确认第 10 节待决项 → 冻结 M1 → M2 PCB 布局（先出布局渲染）→ M3 布线/平面/DRC。
