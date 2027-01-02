# IR-RING V1.1 工作目录

**状态：M6 封板候选包已完成（2027-01-01）；投单前 BOM/工艺闭环已完成（2027-01-02）**：KiCad 原理图/PCB、Gerber/钻孔/CPL/BOM、正反面 3D 渲染与 M6 审核包已生成；DRC 0 违规 / 0 未连接 / 0 原理图差异。BOM-assembly 的 44/44 组 LCSC 料号已补齐，下单工艺已固化（HAL lead-free / 黑色阻焊 + 白色丝印 / 过孔盖油 / 保留 LED 开窗）。正式 `kicad/` 与 `outputs/manufacturing/` 已同步为 M6 封板候选版，PCB/Gerber/钻孔/CPL 未再改动。
**基线规格：** `../ir-ring-v1-1-参考dacha-施工规格.md`

## 当前正式文件（M6）

| 文件 | 说明 |
| --- | --- |
| `kicad/IR-RING-V1.1.kicad_sch` + `01..07_*.kicad_sch` | M1 冻结的层次原理图（KiCad 10） |
| `kicad/IR-RING-V1.1.kicad_pcb` | **M6 封板候选 PCB**：2 层 55×55 mm、Ø18 中心孔、4×Ø3.2 固定孔、1.6 mm；DRC 0/0/0 |
| `kicad/IR-RING-V1.1.kicad_pro` | 对应工程/规则文件 |
| `outputs/manufacturing/` | 正式制造文件：9 层 Gerber + gbrjob（Revision V1.1 / HAL lead-free）、PTH 117 孔 / NPTH 4×Ø3.2 mm、CPL、SMT 装配 BOM（44 组/87 颗，LCSC 44/44 已补齐）、排除清单、`IR-RING-V1.1-下单工艺与BOM采购说明.md` |
| `outputs/IR-RING-V1.1-M6-封板审核包-20270101.zip` | M6 原始封板审核包（2027-01-01 历史快照，BOM 为空版） |
| `outputs/IR-RING-V1.1-投单包-20270102.zip` | 投单归档包：更新后制造包（LCSC 已补齐 + 工艺说明 + 审核说明 + MANIFEST） |
| `outputs/IR-RING-V1.1-M6-审核说明.md` | M6 改动、实测状态与残留项 |
| `outputs/IR-RING-V1.1-M6-DRC.json` | M6 KiCad DRC：0/0/0 |
| `outputs/IR-RING-V1.1-M6-audit.json` | M6 统计与网络线宽/过孔摘要 |
| `outputs/IR-RING-V1.1-M6-3D-top.png` / `-bottom.png` | M6 正反面 3D 渲染 |
| `outputs/m6_final/` | M6 审核包展开目录（与 zip 同源） |

## M6 实测摘要

- DRC：violations 0 / unconnected 0 / schematic_parity 0；1401 段走线（F.Cu 593 / B.Cu 808），113 过孔，最小线宽 0.15 mm。
- `SW_A`：17.05 mm / 0 过孔 / 0.15 占比 0%。
- `SW_B`：18.64 mm / 0 过孔 / 0.15 占比 0%。
- `LDO_FB`：5.62 mm / 0 过孔 / 0.25 mm / 纯 B.Cu / 0.15 占比 0%。
- `RTN_U3`：22.80 mm / 0 过孔 / 纯 B.Cu（保持与 IGND 隔离）。
- `20V_IR`：43.75 mm；B.Cu 主干 0.5 mm（C_SHDN 焊盘间隙 0.38 mm 颈缩），1 过孔；F.Cu TP1 支路保留 0.15 mm。
- `20V_FUSED`：43.70 mm / 0 过孔；F1/U3/R_UV1/R_SHDN 主干 0.4–0.6 mm，右侧长支路 0.15 mm。
- `V_LIMITED`：189.45 mm / 6 过孔（较 M4 少 1 个）；C_BULK1↔C_BULK2 主回路由 0.15 mm 改道加宽为 1.0 mm 单层无过孔；0.15 占比 62.5%→49.5%，其余逻辑/分压支路保留细线。
- M6 微调：`F1` x -0.2 / y +0.8 mm；`R_UV1` y +0.4 mm；`OVP_FD` 过孔 (-5.28, 23.05)→(-5.28, 23.50) 并同步 F.Cu 起点；U3 周边 `UVLO_FD/OVP_FD/SHDN_FD` 与 20V 主干拆线重布。

## 制造与下单前确认

- Gerber：F/B.Cu、F/B.Paste、F/B.Silkscreen、F/B.Mask、Edge.Cuts；gbrjob 为 Revision V1.1、HAL lead-free、2 层 1.6 mm。
- 钻孔：PTH 117 孔（0.30 mm×110、0.40 mm×2、0.45 mm×1、0.95 mm×4），NPTH 4×Ø3.2 mm。
- 贴装：SMT 87（bottom 78 / top 9），J1 单列手焊；`IR-RING-V1.1-CPL.csv` / `-CPL-SMT.csv` / `-CPL-hand-THT.csv` 与 `-BOM-assembly.csv` 位号一致。
- BOM：`IR-RING-V1.1-BOM-assembly.csv` 44/44 组 LCSC 已补齐（2027-01-02），J1 手焊 `C144395` 已补入 `BOM-excluded.csv`；重点核对及库存快照见 `outputs/manufacturing/IR-RING-V1.1-下单工艺与BOM采购说明.md`。
- 下单工艺：HAL lead-free、黑色阻焊 + 白色丝印、过孔盖油、保留 LED 焊盘开窗（D1–D8 每颗 3 个 F.Mask 开窗）；2 层 1.6 mm 默认叠层外层 1 oz 不升铜厚。
- 仍需结构确认：C_BULK1/2 选用 470uF/50V **D10×L12.5 mm**（`C22469994`），高度比封装标称 10.5 mm 多 2.0 mm，装机前确认背面净空 ≥12.5 mm；以及 CAM-CARRIER J4 与 J1 线序、LT-9281 镜头配合、灯板与载板叠高 ≥14 mm 干涉检查。

## 历史规划与审核文档

| 文件 | 说明 |
| --- | --- |
| `IR-RING-V1.1-完整规划-审核稿-v0.4-M1冻结版.md` | M1 冻结版完整规划（历史基线） |
| `IR-RING-V1.1-完整规划-审核稿-v0.3.md` | 上一版规划（历史） |
| `IR-RING-V1.1-完整规划-审核稿-v0.2.md` | 早期规划（历史） |
| `IR-RING-V1.1-画板前校核与待决项-v0.1.md` | 首轮 Gate 1/2/3 校核记录（历史） |
| `outputs/IR-RING-V1.1-M1-原理图.pdf` / `-M1-00_*..07_*.png` | 8 页原理图 PDF 与逐页预览 |
| `outputs/IR-RING-V1.1-ERC.rpt` / `IR-RING-V1.1.net` | ERC 0 违规 / 网表 60 网络 100 位号 |
| `outputs/IR-RING-V1.1-BOM.csv` / `-BOM-grouped.csv` | BOM 原表与分组表 |
| `outputs/ref_datasheets/` / `ref_dacha/` | 数据手册与 Dacha 参考工程导出资料（只读参考） |

注：`work/` 为绘制/布线/迭代脚本与临时工具（含 Freerouting 二进制及大量中间板文件），不纳入 Git；最终可交付文件均在 `kicad/` 与 `outputs/`。
