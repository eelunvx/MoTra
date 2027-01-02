# MotraCAM-CARRIER-V1.3（首版验证板打样制造包）

日期：2027-01-02

状态：**V1.3 首版验证板制造发布版（含 2027-01-02 P0 电源保护/DNP 整改）**。基线为分支 `motracam-v1.3-relayout90` 提交 `654419a`；2027-01-02 在不改板框/布局/铜皮的前提下更新原理图/PCB 参数与 DNP、重导制造文件；正式 PCB 为 `MotraCAM/kicad/V1.3/MotraCAM-CARRIER-V1.3.kicad_pcb`。

> 下单和贴装只使用本目录 `MotraCAM/manufacturing/V13_final/` 的制造文件，不要混用 `MotraCAM/output/review_v12_routed/` 等旧版制造包。

## 关键指标

- **DRC 全清零**：`kicad-cli pcb drc --severity-all --schematic-parity` 实测 **0 violations / 0 unconnected / 0 schematic_parity**（沿用工程既有 7 项 ignored_checks）。
- **板框/叠层**：90 × 90 mm，4 层 FR4，1.6 mm，外层 1 oz / 内层 0.5 oz；铜面处理 **ENIG**；`job.gbrjob` 中板厚 1.6 mm、Finish ENIG、LayerNumber 4。
- **版图统计**：142 footprints / 543 pads / 3349 track segments / 512 vias（整改未改布局/铜皮）。走线分段：F.Cu 2056 / B.Cu 1208 / In2.Cu(PWR) 85。过孔：0.60/0.30 mm × 500、0.50/0.30 mm × 7、0.70/0.35 mm × 3、0.80/0.40 mm × 2。
- **电源保护/DNP 整改（2027-01-02，无铜皮改法）**：`R4=51.1k 0.1%`、`R5=10k 0.1%`（5V_BUCK 约 4.888 V，最坏约 4.83–4.95 V）；`R14=100k 0.1%`、`R15=30.9k 0.1%`（OVP 约 5.01–5.20 V）；`R8=36.5k 1%`（UVLO 最坏 EN 约 1.28 V > 1.228 V）；`R19=931R 1%`（限流典型约 3.58 A、最小约 3.2 A）；`R32`、`R40` 标 DNP 且不进 BOM/CPL。
- **PCB SHA-256**：`5715d730839ef4ddc566b59650faea4396ccabc8f5be6379743b32d7db82b0a1`。
- **根原理图 SHA-256**：`5a6779f49328aae6b0321fab7dfdd49beb44e7f4c04a8b7a0a94f5fe79466438`。

## 内层铜皮（独立核验已接受的首版形态）

- **In1.Cu（GND）**：0 条信号走线、1 个完整轮廓，顶层高速与模拟线参考地完整无割裂。
- **In2.Cu（PWR）**：85 段走线全部为直流/低速线（EN_5V 17、OVLO_5V 23、PG_5V 4、PGTH_5V 20、DVDT_5V 10、UART_MCU_RX 3、UART_MCU_TX 4、I2C_SDA_MCU 2、CAM_RX_N 2），无开关节点与高频时钟。
- **5V_CM0**：1 个完整轮廓。
- **5V_BUCK**：2 个轮廓（约 519.4 mm²），无孤立碎铜、连通性为 0；该形态经独立全量核验确认可接受，首版验证板够用。

## 关键信号与电源

- **CSI 6 线（CK / D0 / D1）**：全部 23.625 mm、F.Cu、0 过孔、0.000 mm 偏斜。
- **USB_DP / DN**：26.524 / 26.397 mm、F.Cu、0 过孔、0.127 mm 偏斜。
- **SDIO 6 线**：全部 F.Cu、0 过孔、41.772–46.536 mm（最大偏斜 4.764 mm ≤ 5 mm）。
- **COMP_BUCK / COMP_RC**：4.515 / 1.797 mm、F.Cu、0 过孔。
- **CAM RS-422 分支总长**（补接 TP16/TP17/R32 后）：CAM_TX 42.333 / 41.307 mm（1 / 4 孔）；CAM_RX 32.888 / 32.209 mm（2 / 2 孔，其中 CAM_RX_N 有 10.90 mm 在 In2.Cu）。主干短直，建议首板实测 8 MBaud / 5 m 误码率。
- **功率线宽**：PORT_VCC_RAW/FUSED、20V_PROTECTED、20V_IR、SW_BUCK 以 0.25 mm 为主（SW_BUCK 有 4.90 mm 在 B.Cu / 2 孔）；按单相机稳态 0.3–0.5 A 与灯环 3.6% 占空比脉冲，首板需实测满载下 U1/L1/D3、20V_PROTECTED 与 SW_BUCK 温升；量产 V1.4 再评估加宽至 0.5–0.8 mm。

## 目录结构

| 路径 | 内容 |
|---|---|
| `Gerber/` | 11 层 Gerber：F.Cu、GND(In1)、PWR(In2)、B.Cu、F.Mask、B.Mask、F.Silkscreen、B.Silkscreen、F.Paste、B.Paste、Edge.Cuts + `MotraCAM-CARRIER-V1.3-job.gbrjob` |
| `Drill/` | 独立 PTH/NPTH Excellon、钻孔报告与孔位图：`*-PTH.drl`、`*-NPTH.drl`、`*-PTH-drl_map.gbr`、`*-NPTH-drl_map.gbr`、`*-drill.rpt` |
| `BOM_grouped.csv` | 采购/贴装分组 BOM：95 行、合计 101 颗（按 Value/Footprint 分组，排除 2 颗 DNP、35 个测试点与 4 个 M3 安装孔） |
| `BOM_components.csv` | 140 行非 DNP 板级封装明细（位号、值、封装、面别、坐标、旋转角；全板 142 个封装，剔除 R32/R40 DNP；含测试点与安装孔） |
| `CPL_TOP.csv` | KiCad 10 顶层坐标文件 101 行，与 `BOM_grouped.csv` 逐位号一致 |
| `CPL_BOTTOM.csv` | 仅表头（全板无背面贴装件） |
| `Assembly.pdf` | F.Silkscreen + F.Fab + Edge.Cuts 单页装配图 |
| `DRC_final.json` | 正式工程最终 DRC 原始 JSON（0/0/0） |
| `MotraCAM-CARRIER-V1.3-top.png` | 正式版顶面 3D 渲染图 |
| `交付说明与最终报告.md` | 实测数据、钻孔统计、投产注意事项与首板联调重点 |
| `MANIFEST-SHA256.txt` | 本目录交付文件 SHA-256 校验清单 |
| `MotraCAM-CARRIER-V1.3_制造包.zip` | 本目录制造包压缩归档（不含 zip 自身） |

## 钻孔拆分核对

- **PTH（金属化）535 孔**：0.300 mm × 507、0.350 mm × 3、0.400 mm × 2、0.600 mm × 4（4 槽）、0.650 mm × 5、0.890 mm × 8、1.000 mm × 4、1.570 mm × 2；文件头 `Plated,1,4,PTH`。
- **NPTH（非金属化）8 孔**：0.650 mm × 2、3.200 mm × 4、3.250 mm × 2；文件头 `NonPlated,1,4,NPTH`。
- 512 个过孔（0.3 mm 钻孔）全部在 PTH 文件内；安装孔与 microSD/结构定位孔在 NPTH 文件内；无混合钻孔文件。

## 下单/贴装前人工确认

1. **J1（1.00 mm FPC15 上接/下接）**：实物连接器型号与触点朝向必须与当前 `LT9281_FPC15_PENDING` 封装一致后下单。
2. **J6（CTRL5 实物针序/连接器型号）**：当前仍为 `LT9281_CTRL5_PENDING` 占位封装，需按实物核实针序与封装。
3. **THT 器件**：`J3`（RJ45 20V INPUT）、`J4`（IR-RING 4-PIN）、`J6` 为通孔件，已列入 BOM/CPL 组装清单，请按焊接工艺手焊或另行确认装配方式；其余 98 颗为表贴件，全在顶层。`R32`、`R40` 为 DNP，不贴装、不在 BOM/CPL 中。
4. **R1/R2 20V 开启窗口**：当前简单分压最坏约 14–17 V，未满足 ICD 15.5–16.5 V；V1.3 仅记录偏差，V1.4 需加外部比较器/监控实现窗口。
5. **阻抗与实测**：USB 90 Ω / RS-422 与 CSI 100 Ω 为设计目标，未做板厂阻抗条实测；首板按报告中的联调项目实测。
6. **固件并行验证**：`piCore-16.0.0` 下 `bcm2835-unicam.ko` 采集验证与本制造包并行推进，不阻塞首版 PCB 打样。

## 版本来源

- 基线：分支 `motracam-v1.3-relayout90`，提交 `654419a`（正式封板提交）；2027-01-02 在 `main` 上完成电源保护/DNP 整改并重导制造文件。
- 依据：独立全量核验已通过，准予进入首版验证板打样；In2.Cu 85 段低速/直流走线与 5V_BUCK 2 轮廓形态已明确接受。
